# AGENTS.md

## Cursor Cloud specific instructions

Aegisthus is a **2014-era Netflix batch tool** (a Hadoop MapReduce job + Pig loader) that reads
Cassandra SSTable files and emits a compacted snapshot as JSON/Avro/SSTable. It is **not a
service** — there are no servers, ports, or databases to run. Build/run details live in
`README.md`, the `Makefile`, and `build.gradle`; the notes below only cover the non-obvious
caveats for developing it in this environment.

### Toolchain (already provisioned in the VM snapshot)
- Build uses **Gradle 1.12** (via `./gradlew`), which **cannot run on the system JDK 21**. An
  old JDK is installed at `/opt/java/jdk8` (JDK 7 is also at `/opt/java/jdk7`). `JAVA_HOME` is
  exported to `/opt/java/jdk8` in the agent's `~/.bashrc`; if you run `gradlew` from a shell
  that didn't source it, prefix commands with `JAVA_HOME=/opt/java/jdk8`.
- `~/.gradle/init.gradle` transparently repairs the dead 2014 dependency setup and is required
  for any Gradle command to succeed. It: (1) rewrites Gradle 1.12's `mavenCentral()`/`jcenter()`
  (plaintext `http://`, now HTTP 501) to `https://repo1.maven.org/maven2`; (2) redirects the
  shut-down NetflixOSS bintray repo to Central; (3) adds `mavenLocal`; and (4) redirects the
  no-longer-published `license-gradle-plugin:0.6.1` to `0.7.0` (it is never applied — see
  `gradle/license.gradle` which is commented out in `build.gradle`).
- The plugin `gradle-release:gradle-release:1.1.5` (applied by `gradle/release.gradle`) also
  only ever existed on the dead bintray repo. A minimal **stub** implementing just the surface
  `gradle/release.gradle` uses is installed to `~/.m2/repository/gradle-release/gradle-release/1.1.5/`
  (source kept at `~/.gradle-stubs/gradle-release/`). It provides the `release` task/tasks and a
  `git.requireBranch` config only; it does **not** perform real releases (not needed for dev).

### Build
- `./gradlew build` — compiles all 5 modules and produces the fat jars under
  `<module>/build/libs/aegisthus-*-0.3.4.jar`.

### Tests (important caveats)
The default `./gradlew test`/`build` runs the test task but is **misleading**: the Spock
integration spec reports **0 tests** and the TestNG unit test is **silently skipped**. Both are
pre-existing config issues in this old project (do not "fix" them by editing the build). Run the
tests directly instead:

- **Unit tests** (`aegisthus-core`, TestNG). The Gradle `test` task defaults to JUnit, so it
  never runs them. Run directly (expect `6 tests, 0 failures`):
  ```
  ./gradlew :aegisthus-core:test :aegisthus-core:testClasses   # compile + deps
  CP="aegisthus-core/build/classes/main:aegisthus-core/build/resources/main:aegisthus-core/build/classes/test:$(printf %s "$(./gradlew :aegisthus-core:dependencies --configuration testRuntime -q >/dev/null 2>&1; echo)")"
  # simpler: reuse the module's testRuntime classpath (see runtime-classpath recipe below)
  java -cp "<aegisthus-core main+test classes>:<testRuntime cp>" org.testng.TestNG \
    -testclass com.netflix.aegisthus.tools.AegisthusSerializerTest
  ```
- **Integration tests** (`aegisthus-test`, Spock on the Hadoop local job runner). Two gotchas
  make the Gradle test task report 0 tests: (a) an old `junit:4.8.1` (transitive from Hadoop)
  shadows the `junit-dep:4.10` that Spock needs, and (b) `com.netflix.Aegisthus.main` calls
  `System.exit` unless `-Daegisthus.exit=false`, which kills the in-process test JVM after the
  first iteration. Run directly with JUnit 4.10 first and exit disabled (expect `OK (10 tests)`):
  ```
  CP="aegisthus-test/build/classes/test:aegisthus-test/build/resources/test:<testRuntime cp WITHOUT junit/junit/4.8.1>"
  java -Xmx2g -Daegisthus.exit=false -cp "$CP" org.junit.runner.JUnitCore AegisthusIntegrationSpec
  ```

### Running the application (end-to-end)
There is **no `hadoop` CLI** installed, so the `Makefile` `test20`/`test21` targets won't run
as-is. The fat `aegisthus-hadoop` jar does **not** bundle `avro`/`pig` (they are `compile`, not
`includeInJar`), so run with the module's full runtime classpath and let Hadoop use its local
job runner:
```
# get the runtime classpath of a module (works for any module):
cat > /tmp/cp-init.gradle <<'EOF'
allprojects { p -> p.tasks.create('printRuntimeCp') { doLast {
  if (p.plugins.hasPlugin('java')) { println 'CP_BEGIN'; println p.configurations.runtime.asPath; println 'CP_END' } } } }
EOF
./gradlew :aegisthus-hadoop:printRuntimeCp -q --init-script /tmp/cp-init.gradle \
  | sed -n '/CP_BEGIN/,/CP_END/p' | sed '1d;$d' > /tmp/rtcp.txt

JAR=aegisthus-hadoop/build/libs/aegisthus-hadoop-0.3.4.jar
java -Xmx1G -cp "$JAR:$(cat /tmp/rtcp.txt)" com.netflix.Aegisthus \
  -inputDir testing/test_table -output /tmp/aeg_out
# -> /tmp/aeg_out/aeg-00000 contains "<rowkey>\t<json>" lines; _SUCCESS marker on success.
```
Sample SSTable inputs live in `testing/test_table/` and `aegisthus-test/src/test/resources/testdata/`.

### Lint / static analysis
Checkstyle/FindBugs/PMD/Cobertura are configured in `gradle/check.gradle` but are **disabled by
default** (the `apply from: 'gradle/check.gradle'` line is commented out in `build.gradle`), so
there is no active lint step.

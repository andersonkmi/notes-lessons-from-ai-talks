# Maven vs. Gradle: When to Choose Which

Both are mature and work well for most JVM projects, so the choice mostly depends on how much you
value convention over flexibility.

## 1. Consider Maven when

- **The build is standard.** Compile, test, package, publish. Maven's fixed lifecycle covers this
  with almost no configuration:
  `validate → compile → test → package → verify → install → deploy`.
- **You want builds that look alike.** Every Maven project has the same structure, so anyone can
  open any `pom.xml` and find their way around. This helps a lot in large organizations.
- **You want it declarative.** XML is verbose, but it can't run logic. That stops people from
  turning the build into a program.
- **Your tooling assumes it.** Some enterprise environments, older CI setups and corporate parent
  POMs expect Maven.
- **You're building a library with simple needs.** Publishing to Maven Central is very well
  documented for Maven.

## 2. Consider Gradle when

- **The build has custom logic.** Code generation, conditional steps or unusual packaging are
  tasks you write in Kotlin or Groovy. In Maven they'd mean writing a plugin.
- **Build speed matters.** Gradle has incremental builds, a build cache (local and remote), a
  configuration cache and a daemon. On large multi-module projects this can make builds much faster.
- **You're doing Android.** Gradle is effectively required.
- **You're writing Kotlin.** The Kotlin DSL (`build.gradle.kts`) gives you type safety and IDE
  autocomplete. Kotlin Multiplatform is Gradle-only.
- **You have a large monorepo or multi-module project.** Version catalogs
  (`gradle/libs.versions.toml`), convention plugins in `build-logic` and composite builds scale
  better than deep POM inheritance.

## 3. Trade-offs

| | Maven | Gradle |
|---|---|---|
| Learning curve | Low | Higher (the task graph, configuration vs. execution phases) |
| Flexibility | Limited by design | Very high, which makes messy builds easy |
| Performance | Fine; slower on big builds | Better, thanks to caching and incremental work |
| Predictability | High | Depends on team discipline |
| Upgrades | Rarely break | Major versions deprecate APIs fairly often |

**Rule of thumb:** use Maven unless you have a concrete reason to choose Gradle, like speed at
scale, custom build logic, Android or Kotlin. If a Gradle build stays boring, it's a good build.
If you're constantly fighting Maven to do something custom, it's time to switch.

## 4. Gotcha: configuration vs. execution phase in Gradle

A Gradle build runs in three phases: **initialization** (which projects take part),
**configuration** (evaluates every build script and builds the task graph) and **execution**
(runs only the tasks that were requested).

Code placed directly in a task's configuration block runs on *every* build, even when that task
isn't executed:

```kotlin
tasks.register("hello") {
    println("Configuring hello")        // runs during configuration, on every build
    doLast {
        println("Executing hello")      // runs only when 'hello' is executed
    }
}
```

Doing expensive work (network calls, reading files) at configuration time slows down every build
and breaks the configuration cache. Put actual work in `doFirst`/`doLast` or in task actions, and
prefer `tasks.register` (lazy) over `tasks.create` (eager).

## 5. Gotcha: dependency version conflicts resolve differently

When two dependencies need different versions of the same library:

| Tool | Strategy | Result |
|---|---|---|
| Maven | **Nearest wins**: the version closest to your project in the dependency tree wins; on a tie, the one declared first | Can silently pick an *older* version |
| Gradle | **Highest wins**: the highest requested version is chosen | Can silently pick a *newer* version |

So the same set of dependencies can resolve to different versions depending on the tool. To see
and control what is happening:

- Maven: `mvn dependency:tree -Dverbose`, and pin versions in `<dependencyManagement>` or import
  a BOM.
- Gradle: `./gradlew dependencies` and `./gradlew dependencyInsight --dependency <name>`, and pin
  versions with platforms/BOMs, `constraints { }` or `strictly`.

## 6. Going deeper

- [Gradle docs: Build Lifecycle](https://docs.gradle.org/current/userguide/build_lifecycle.html)
- [Gradle docs: Configuration Cache](https://docs.gradle.org/current/userguide/configuration_cache.html)
- [Gradle docs: Dependency resolution](https://docs.gradle.org/current/userguide/dependency_resolution.html)
- [Maven: Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Maven: Introduction to the Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
  (covers dependency mediation)
- *Maven: The Complete Reference* (Sonatype), free online
- *Gradle in Action*, Benjamin Muschko (good conceptual base; its examples are older)
- Cédric Champeau's blog (melix.github.io): convention plugins and version catalogs

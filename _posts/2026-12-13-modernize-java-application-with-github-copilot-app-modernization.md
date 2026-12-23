---

layout: post
title: "Modernizing a Java application with GitHub Copilot App Modernization"
categories: [java,devex,ai,programming]

---

![GitHub Copilot App Modernization](/assets/image_github_copilot_app_modernization.png)

# Moving from Spring Boot 2.x and Java 11 to Spring Boot 4.x and Java 25

You are looking for an easy way to upgrade your application, [**GitHub Copilot App Modernization**](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization) is your best tool. In this use case, I will show you how you can easily migrate your Spring Boot/Java application from Spring Boot `2.7.3` and Java 11 to Spring Boot `4.2.1` and Java 25. Even though I used GitHub Copilot App Modernization to organize the work, I still reviewed the plan, checked the changes, and ran the tests throughout the upgrade.

## The starting point

```
Project:        application-numerology (Spring Boot REST API)
Before:         Java 11, Spring Boot 2.7.3, Maven, javax.* APIs
Goal:           Java 25, Spring Boot 4.2.1, jakarta.* APIs
Test baseline:  142 tests, 0 failures, 0 errors
```

The project already had a useful structure: controllers, services, repositories, configuration, and a separate model layer. It also had a full Surefire test suite and a `.github/copilot-instructions.md` file describing project conventions such as constructor injection, the API-key authentication filter and many other instructions.

## Install the plugin

Depending on your IDE, IntelliJ or VSCode you have to install the plugin before we start the migation.

### IntelliJ plugin installation

In your IDE, go to File > Plugins, search for _GitHub Copilot Modernization_ and install it.
You have noticed, the name of the actual plugin is: _GitHub Copilot ~~App~~ Modernization_

![GitHub Copilot App Modernization](/assets/image_intellij_ghc_modernization_plugin.png)

### VSCode plugin installation

In your IDE, click on the extensions download section at the wright or call this short cut: `Ctrl + Shift + X` and search for _GitHub Copilot Modernization_ and install it.

![GitHub Copilot App Modernization](/assets/image_vscode_ghc_modernization_plugin.png)

I am using IntelliJ. When the installation is finished, you will have access to this menu on the left side.

![GitHub Copilot App Modernization](/assets/image_intellij_ghc_modernization_plugin_installed.png)

## Start the Assessment

We have the plugin installed and what we do next? The first thing to do is to click on: **Start Assessment**. This step is very important in your modernization process. Clicking "Start Assessment" doesn't just run a quick scan. It actually spins up a whole local workspace — a brand-new `.github/modernize/` folder — where the assessment engine (AppCAT, Microsoft's App Code Assessment Tool) stores everything it produces: its configuration, its logs, and its final report. Nothing here gets committed to git — every subfolder ships with its own `.gitignore` containing just * wildcard, so these are working artifacts, not source code.

###  What actually gets created

**appcat/** */ — this is the "driver's seat" of the assessment:
- **assessment-plan.md**: a human-readable summary of what's about to run: target platform (azure-aks), capability (openjdk25), OS (linux), mode (full).

- **assessment-config.yaml** the actual knobs you can tweak (target, capability, OS, analysis depth) before re-running, with inline documentation and examples baked right into the comments.

- **appcat.log** and **result/analysis.log** / **result/shim.log**: raw execution logs from the CLI run.

- **result/report.json** and **result/dependencies.json** — the structured output: issues found, story points, dependency inventory.

**assessment/**: a second, report layer sitting on top of AppCAT: copilot/engines/appcat/ mirrors the same log/report pair.

- **copilot/engines/security/cweChecklist/**: this one's interesting: it breaks security findings into categories (injection-attacks, credentials-secrets, memory-safety, concurrency-synchronization, file-path-security, code-quality), each its own JSON file, mapped to CWE references.

- **copilot/engines/facts/**.facts-dispatched:  just a timestamp marking when the "facts" discovery step fired.

- **copilot/reports/report-<timestamp>/report.json**: the final consolidated report: metadata (domains scanned: cloud-readiness, security, java-upgrade), a summary with severity/category charts, and per-project issue details.

**_Warning_**: It is very important to take a closer look at the generated plan. Not all the files but at least the **assessment-plan.md**. You are free to adapt it to meet your own requirements during the migration process.

## Upgrade Runtime & Frameworks

For the next step, you have to execute the migration plan that has been generated. For this, you click on: **Upgrade Runtime & Frameworks** or you can take the control and type your own prompt:

```
Upgrade this project to Spring Boot 4 and Java 25 using the assessment plan generated
```

The App Modernization tools inspected the project and produced a six-step plan:

```
Step 1: Setup Environment
Step 2: Setup Baseline
Step 3: Upgrade Build and Dependencies
Step 4: Fix Compilation Errors
Step 5: Fix Test and Runtime Issues
Step 6: Final Validation
```

The plan included the files involved and a condition for completing each step. For example, the baseline step required a successful build and a record of the existing test results. The final step required another full test run and a check for remaining legacy references.

This step is very safe because the changes are automatically made on a _new branch_ and not in your _main branch_.

### Making the upgrade

The work was split into separate commits. Some of the commits included the build and test status:

```
68eb3be Step 1: Setup Environment - Compile: N/A
9a7e6ed Step 2: Setup Baseline - Compile: SUCCESS, Tests: 142/142 passed
9e11b80 Step 3: Upgrade Build and Dependencies for Java 25 - Compile: SUCCESS
7670345 Step 6: Final Validation - Compile: SUCCESS, Tests: 142/142 passed
```

The main build changes were:

- Updating `spring-boot-starter-parent` from `2.7.3` to `4.2.1` (the last version of Spring Boot at this moment).
- Updating `java.version` to `25`.
- Moving validation imports from `javax.validation` to `jakarta.validation`.
- Updating code affected by the Spring Boot and dependency changes.

The final result was:

```
142 tests passed
0 failures
0 errors
```

That matched the baseline, which was the most important result of the upgrade.

## Migrate to Azure

Here this is the third step, at this point our application is migrated but we left this step for the moment. It will be detailled in another post.😊

## Final result

The application moved from Spring Boot `2.7.3` and Java 11 to Spring Boot `4.2.1` and Java 25. The migration included the Jakarta namespace changes and the dependency updates required by Spring Boot 4.

The upgrade was easier to manage because it was divided into small steps with a test baseline and separate commits. Copilot helped with the investigation and repetitive fixes, but the useful part of the process was the combination of a reviewed plan, incremental changes, and repeated validation.

Modernizing applications has not been more easy than it is, in this new era of AI. AI Agents are here to help you and make your life easy. **Why are you still working on your old systems knowing you can easily migrate each of them?**

### Some useful links

1. The source code is available on [GitHub](https://github.com/HattoriHenzo/application-numerology-modernization) | Checkout **appmod/java-upgrade-20261129235124**
2. [GitHub Copilot modernization](https://learn.microsoft.com/en-us/azure/developer/github-copilot-app-modernization/overview)
3. [GitHub Copilot modernization - Java](https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java)
4. [Spring Boot 4.0 Migration Guide](https://spring.io/blog/2024/07/29/spring-boot-4-0-is-here/)
5. [Modernizing Java Applications using GitHub Copilot Modernization Agent](https://www.youtube.com/watch?v=w7l0tj1qnGY)

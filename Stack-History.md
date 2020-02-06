# CHANGE HISTORY

* 0.1.5 (https://github.com/appsody/stacks/pull/627) - Default template now uses JUnit 5.  

No problem if you 'init' a new project or if you continue to use your previously-init'd project, but if you copy/paste your tests over (or from another source like a blog post), the tests won't work on the newly-init'd project.

* 0.1.7 (https://github.com/appsody/stacks/pull/635) - Update LMP version to 3.2

This change also adds a requirement for this LMP version. The enforcer plugin will fail the build if another version is configured. Also with this change, we are no longer having Appsody watch the pom.xml. 
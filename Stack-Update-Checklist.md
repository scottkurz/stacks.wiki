## Update Checklist for the Java-openliberty stack
* When changing the openliberty release level update liberty_version in stack.yaml and do a find on the previous version in the README.md and replace it with the new liberty version.

## Breaking changes
* 0.1.5 (https://github.com/appsody/stacks/pull/627) - Default template now uses JUnit 5. Tests may break for existing users. 
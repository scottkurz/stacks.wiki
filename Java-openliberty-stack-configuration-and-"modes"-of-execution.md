The java-openliberty stack offers three "modes" of execution, and the Liberty Maven plugin configuration for each is a bit different. Here is an attempt to keep track of these differences for our own sake as stack developers. 

## Image development

This is the standard appsody development experience. A user issues `appsody run/debug/test` and their application is mounted, built and run in the prebuilt stack development container. 

* Open Liberty is pre-installed in the stack image. In Dockerfile-stack, a profile is enabled in the parent pom (`image-install`) that configures the `runtimeInstallDirectory` property in the LMP. This tells the LMP where to install the OL runtime. 

* At runtime, a separate parent pom profile (`image-run`) is enabled that configures the `installDirectory` property in the LMP. This tells the LMP that OL is _already_ installed at a certain location.

## "Host mode" development 

It's important to keep this appsody project usable from a straight Maven perspective. For example, a user should be able to issue `mvn liberty:dev` and get mostly the same experience as `appsody run` just without the container. Moreso, a user may want to list dependencies or issue any number of maven commands that they are used to during their development cycle.

Highlights:

* Open Liberty is installed to the user's `target` directory. (No preinstallation as in the image development mode.

## Appsody Build

This mode is "outside" of the development space but worth mentioning. A user issues `appsody build` to build an image of their application.

Highlights:

* No mounting of local .m2 or application
* Dockerfile used to build the image (not Dockerfile-stack)
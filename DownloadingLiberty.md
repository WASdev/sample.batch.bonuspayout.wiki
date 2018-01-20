# Downloading Liberty

***NOTE:***  There is no need to download and install WAS Liberty to run this sample.   You can use the [maven build](Using-Maven) which automatically downloads one to run the sample against.

## Instructions

There are lots of ways to install WebSphere Liberty. 

To download just the Liberty runtime, go to the [wasdev.net Downloads page][wasdev], and choose between the [latest version of the runtime][wasdev-latest] or the [latest beta][wasdev-beta]. You can also download Liberty via [Eclipse and WDT](https://developer.ibm.com/wasdev/downloads/liberty-profile-using-eclipse/).

There are several convenience archives for downloading pre-defined content groupings to choose from.  And you can always later add additional features from the repository using the [installUtility][installUtility] or the [maven][maven-plugin]/[Gradle][gradle-plugin] plugins.

Note that you will need a version of Liberty that has support for the ***batchManagement-1.0*** feature and (optionally) ***cdi-1.2*** for this sample.

## Example install 

Since at the time of this writing,  there is not a download which includes the ***batchManagement-1.0*** feature, a good approach would be to download the Java EE 7 Web Profile or [Java EE 7 Full Platform](https://developer.ibm.com/wasdev/downloads/#asset/runtimes-wlp-javaee7) asset, (each of which includes ***cdi-1.2***). 

Then use one of the tools (such as [installUtility][installUtility]) for adding the ***batchManagement-1.0*** feature afterwards.  

E.g.:

   ```
   $ ./wlp/bin/installUtility install batchManagement-1.0 --acceptLicense
   ```


[wasdev]: https://developer.ibm.com/wasdev/downloads/
[wasdev-latest]: https://developer.ibm.com/wasdev/downloads/liberty-profile-using-non-eclipse-environments/
[wasdev-beta]: https://developer.ibm.com/wasdev/downloads/liberty-profile-beta/
[installUtility]: https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.nd.multiplatform.doc/ae/rwlp_command_installutility.html
[maven-plugin]: https://github.com/WASdev/ci.maven
[gradle-plugin]: https://github.com/WASdev/ci.gradle


## Links

* Jump to [main page](..)


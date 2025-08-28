# Issue:

Running `mvn package` on Linux fails, whereas it works on Windows...

### Windows output

`mvn package` output on Windows:

```
[INFO] Scanning for projects...
[INFO] Starting Maven Build for Flogo App.................................
[INFO] 
[INFO] -------------------< com.tibco.flogo:SampleFlogoApp >-------------------
[INFO] Building SampleFlogoApp 1.0.0
[INFO]   from pom.xml
[INFO] -------------------------------[ flogo ]--------------------------------
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-resources-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Latest version of plugin org.apache.maven.plugins:maven-resources-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-resources-plugin
[INFO] Selected plugin org.apache.maven.plugins:maven-resources-plugin:3.3.1
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-2: The plugin org.apache.maven.plugins:maven-install-plugin:4.0.0-beta-2 requires Maven version 4.0.0-rc-2
[INFO] Latest version of plugin org.apache.maven.plugins:maven-install-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-install-plugin
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-install-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Selected plugin org.apache.maven.plugins:maven-install-plugin:3.1.4
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-2: The plugin org.apache.maven.plugins:maven-compiler-plugin:4.0.0-beta-2 requires Maven version 4.0.0-rc-2
[INFO] Latest version of plugin org.apache.maven.plugins:maven-compiler-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-compiler-plugin
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-compiler-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Selected plugin org.apache.maven.plugins:maven-compiler-plugin:3.14.0
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-2: The plugin org.apache.maven.plugins:maven-deploy-plugin:4.0.0-beta-2 requires Maven version 4.0.0-rc-2
[INFO] Latest version of plugin org.apache.maven.plugins:maven-deploy-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-deploy-plugin
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-deploy-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Selected plugin org.apache.maven.plugins:maven-deploy-plugin:3.1.4
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ SampleFlogoApp ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory C:\Workspace\jaybaws\flogo-issues\maven-fails-on-linux\src\main\resources
[INFO]
[INFO] --- flogo:1.0.1:flogobuild (default-flogobuild) @ SampleFlogoApp ---
[INFO] Flogo application binary build started
1.3.2-1232
{
  "executablePath": "C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\target\\SampleFlogoApp.exe",
  "logs": [
    "Starting build the flogo app: C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\SampleFlogoApp.flogo",
    "created stage dir: C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-runtime\\builds\\flogo_3132817607",
    "copying base files",
    "copying base files done",
    "adding buildtype",
    "adding buildtype done",
    "reading go.mod at C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-contributions\\Tibco\\General\\go.mod",
    "run go mod tidy for connector Tibco\\General done",
    "reading contribution.json at C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-contributions\\Tibco\\General\\contribution.json",
    "run go mod tidy for extensions",
    "creating imports.go",
    "creating embedded.go",
    "creating version.go",
    "copied the built app to C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\target\\SampleFlogoApp.exe"
  ],
  "reuseSameBinary": false
}

run completed
{
  "executablePath": "C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\target\\platform\\SampleFlogoApp",
  "logs": [
    "Starting build the flogo app: C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\SampleFlogoApp.flogo",
    "created stage dir: C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-runtime\\builds\\flogo_1408827716",
    "copying base files",
    "copying base files done",
    "adding buildtype",
    "adding buildtype done",
    "reading go.mod at C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-contributions\\Tibco\\General\\go.mod",
    "run go mod tidy for connector Tibco\\General done",
    "reading contribution.json at C:\\Users\\gjaba\\.flogo\\1.3.2-1232\\flogo-contributions\\Tibco\\General\\contribution.json",
    "run go mod tidy for extensions",
    "creating imports.go",
    "creating embedded.go",
    "creating version.go",
    "copied the built app to C:\\Workspace\\jaybaws\\flogo-issues\\maven-fails-on-linux\\target\\platform\\SampleFlogoApp"
  ],
  "reuseSameBinary": false
}

run completed
[INFO]
[INFO] --- resources:3.3.1:testResources (default-testResources) @ SampleFlogoApp ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory C:\Workspace\jaybaws\flogo-issues\maven-fails-on-linux\src\test\resources
[INFO]
[INFO] --- compiler:3.14.0:testCompile (default-testCompile) @ SampleFlogoApp ---
[INFO] No sources to compile
[INFO]
[INFO] --- flogo:1.0.1:flogotest (default-flogotest) @ SampleFlogoApp ---
[INFO] -------------------------------------------------------
[INFO] skipTests flag is set to true. Skipping Test phase.
[INFO] -------------------------------------------------------
[INFO]
[INFO] --- flogo:1.0.1:flogopackage (default-flogopackage) @ SampleFlogoApp ---
[INFO] Flogo packaging started
1.3.2-1232
{
  "logs": [
    "Build Zip exported successfully"
  ],
  "reuseSameBinary": false
}

run completed
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  9.021 s
[INFO] Finished at: 2025-08-28T21:23:08+02:00
[INFO] ------------------------------------------------------------------------
```

### Linux output:

`mvn package` output on Linux:

```
[INFO] Scanning for projects...
[INFO] Starting Maven Build for Flogo App.................................
[INFO] 
[INFO] -------------------< com.tibco.flogo:SampleFlogoApp >-------------------
[INFO] Building SampleFlogoApp 1.0.0
[INFO]   from pom.xml
[INFO] -------------------------------[ flogo ]--------------------------------
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-2: The plugin org.apache.maven.plugins:maven-install-plugin:4.0.0-beta-2 requires Maven version 4.0.0-rc-2
[INFO] Latest version of plugin org.apache.maven.plugins:maven-install-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-install-plugin
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-install-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Selected plugin org.apache.maven.plugins:maven-install-plugin:3.1.4
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-2: The plugin org.apache.maven.plugins:maven-deploy-plugin:4.0.0-beta-2 requires Maven version 4.0.0-rc-2
[INFO] Latest version of plugin org.apache.maven.plugins:maven-deploy-plugin failed compatibility check
[INFO] Looking for compatible RELEASE version of plugin org.apache.maven.plugins:maven-deploy-plugin
[WARNING] Ignoring incompatible plugin version 4.0.0-beta-1: The plugin org.apache.maven.plugins:maven-deploy-plugin:4.0.0-beta-1 requires Maven version 4.0.0-beta-3
[INFO] Selected plugin org.apache.maven.plugins:maven-deploy-plugin:3.1.4
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogobuild (default-flogobuild)'
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogotest (default-flogotest)'
[WARNING] Parameter 'selectiveTestSuites' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[WARNING] Parameter 'deploymentTarget' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[WARNING] Parameter 'saveActivityInputOutput' is unknown for plugin 'flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage)'
[INFO] 
[INFO] --- resources:3.3.0:resources (default-resources) @ SampleFlogoApp ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /home/vagrant/flogo-sample-app/src/src/main/resources
[INFO] 
[INFO] --- flogo:1.0.1:flogobuild (default-flogobuild) @ SampleFlogoApp ---
[INFO] Flogo application binary build started
[WARNING] The build will generate two binaries. One with local operating system for running the unit tests and one linux/amd64 for creating platform build. 
Note that the tests will not be run against the linux/amd64 binary 
1.3.2-1232
{
  "executablePath": "/home/vagrant/flogo-sample-app/src/target/SampleFlogoApp",
  "logs": [
    "Starting build the flogo app: /home/vagrant/flogo-sample-app/src/SampleFlogoApp.flogo",
    "created stage dir: /home/vagrant/.flogo/1.3.2-1232/flogo-runtime/builds/flogo_3674664434",
    "copying base files",
    "copying base files done",
    "adding buildtype",
    "adding buildtype done",
    "reading go.mod at /home/vagrant/.flogo/1.3.2-1232/flogo-contributions/Tibco/General/go.mod",
    "run go mod tidy for connector Tibco/General done",
    "reading contribution.json at /home/vagrant/.flogo/1.3.2-1232/flogo-contributions/Tibco/General/contribution.json",
    "run go mod tidy for extensions",
    "creating imports.go",
    "creating embedded.go",
    "creating version.go",
    "copied the built app to /home/vagrant/flogo-sample-app/src/target/SampleFlogoApp"
  ],
  "reuseSameBinary": false
}

run completed
[INFO] 
[INFO] --- resources:3.3.0:testResources (default-testResources) @ SampleFlogoApp ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /home/vagrant/flogo-sample-app/src/src/test/resources
[INFO] 
[INFO] --- compiler:3.14.0:testCompile (default-testCompile) @ SampleFlogoApp ---
[INFO] No sources to compile
[INFO] 
[INFO] --- flogo:1.0.1:flogotest (default-flogotest) @ SampleFlogoApp ---
[INFO] -------------------------------------------------------
[INFO] skipTests flag is set to true. Skipping Test phase.
[INFO] -------------------------------------------------------
[INFO] 
[INFO] --- flogo:1.0.1:flogopackage (default-flogopackage) @ SampleFlogoApp ---
[INFO] Flogo packaging started
1.3.2-1232
{
  "err": "failed to read flogo-engine binary",
  "errDetails": "open /home/vagrant/flogo-sample-app/src/target/platform/SampleFlogoApp: no such file or directory",
  "reuseSameBinary": false
}

[ERROR] 
java.lang.Exception: Failed to build binary
    at com.tibco.flogo.maven.pack.FlogoPackageRunner.runBuild (FlogoPackageRunner.java:41)
    at com.tibco.flogo.maven.pack.FlogoPackageRunner.run (FlogoPackageRunner.java:16)
    at com.tibco.flogo.maven.mojo.FlogoPackageMojo.execute (FlogoPackageMojo.java:104)
    at org.apache.maven.plugin.DefaultBuildPluginManager.executeMojo (DefaultBuildPluginManager.java:126)
    at org.apache.maven.lifecycle.internal.MojoExecutor.doExecute2 (MojoExecutor.java:328)
    at org.apache.maven.lifecycle.internal.MojoExecutor.doExecute (MojoExecutor.java:316)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:212)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:174)
    at org.apache.maven.lifecycle.internal.MojoExecutor.access$000 (MojoExecutor.java:75)
    at org.apache.maven.lifecycle.internal.MojoExecutor$1.run (MojoExecutor.java:162)
    at org.apache.maven.plugin.DefaultMojosExecutionStrategy.execute (DefaultMojosExecutionStrategy.java:39)
    at org.apache.maven.lifecycle.internal.MojoExecutor.execute (MojoExecutor.java:159)
    at org.apache.maven.lifecycle.internal.LifecycleModuleBuilder.buildProject (LifecycleModuleBuilder.java:105)
    at org.apache.maven.lifecycle.internal.LifecycleModuleBuilder.buildProject (LifecycleModuleBuilder.java:73)
    at org.apache.maven.lifecycle.internal.builder.singlethreaded.SingleThreadedBuilder.build (SingleThreadedBuilder.java:53)
    at org.apache.maven.lifecycle.internal.LifecycleStarter.execute (LifecycleStarter.java:118)
    at org.apache.maven.DefaultMaven.doExecute (DefaultMaven.java:261)
    at org.apache.maven.DefaultMaven.doExecute (DefaultMaven.java:173)
    at org.apache.maven.DefaultMaven.execute (DefaultMaven.java:101)
    at org.apache.maven.cli.MavenCli.execute (MavenCli.java:906)
    at org.apache.maven.cli.MavenCli.doMain (MavenCli.java:283)
    at org.apache.maven.cli.MavenCli.main (MavenCli.java:206)
    at jdk.internal.reflect.NativeMethodAccessorImpl.invoke0 (Native Method)
    at jdk.internal.reflect.NativeMethodAccessorImpl.invoke (NativeMethodAccessorImpl.java:77)
    at jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke (DelegatingMethodAccessorImpl.java:43)
    at java.lang.reflect.Method.invoke (Method.java:569)
    at org.codehaus.plexus.classworlds.launcher.Launcher.launchEnhanced (Launcher.java:255)
    at org.codehaus.plexus.classworlds.launcher.Launcher.launch (Launcher.java:201)
    at org.codehaus.plexus.classworlds.launcher.Launcher.mainWithExitCode (Launcher.java:361)
    at org.codehaus.plexus.classworlds.launcher.Launcher.main (Launcher.java:314)
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  9.289 s
[INFO] Finished at: 2025-08-28T21:24:21+02:00
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal com.tibco.plugins:flogo-maven-plugin:1.0.1:flogopackage (default-flogopackage) on project SampleFlogoApp: Failed to build Flogo Application : Failed to build binary -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
```

...
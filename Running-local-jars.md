### Running local jar file with its dependencies
Let's suppose that my-app.jar is a maven created jar (contains META-INF/maven files) with a number of dependencies. Nuts 
is able to download on the fly needed dependencies, detect the Main class (no need for MANIFEST.MF) and run the 
application. If more than one class have been detected with main method, nuts will ask for the current class to run.

You also may run a local file, nuts will behave as if the app is installed (in the given path, an no need to invoke install command). 
Dependencies will be downloaded as well (and cached in the workspace ~/.nuts/default-workspace)

```bash
nuts my-app.jar some-argument-of-my-app
```
If you need to pass JVM arguments you have to prefix them with "--nuts" so if you want to fix maximum heap size use 
--nuts-Xmx2G instead of -Xmx2G

```bash
nuts my-app.jar --nuts-Xms1G --nuts-Xmx2G some-argument-1-of-my-app some-argument-1-of-my-app
```

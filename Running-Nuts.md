### Running a deployed artifact
You can run any jar using nuts as far as the jar is accessible from one of the supported repositories.
By default, nuts supports:
 + maven central
 + local maven folder (~/.m2)
The jar will be parsed to check form maven descriptor so that dependencies will be resolved and downloaded on the fly.
Then, all executable classes (public with static void main method) are enumerated. You can actually run any of them when prompted. Any jar built using maven should be well described and can be run using its artifact id.

### Artifact Ids
Nuts ids are a string representation of a unique identifier of the artifact. It has the following form :
  + groupId:artifactId#version
for instance, to install netbeans-launcher (which is a simple UI helping launching multiple instance of netbeans), you can issue

```bash
  nuts net.vpc.app:netbeans-launcher#1.2.1
```
You do agree that this can be some cumbersome to type this command to run the launcher. So you can simplify it to :
```bash
  nuts netbeans-launcher
```
In this form, nuts will auto-detect both the groupId and the version. Te group id is detected if it is already imported (we will see later how to add a groupId import). In this case, there are a couple of default groupIds that are automatically imported :
  + net.vpc.app (handles various applications of the author)
  + net.vpc.nuts.toolbox (handles various companion tools of nuts, such as nsh, nadmin, ndi, ...)
and it turns out, hopefully that netbeans-launcher belongs to an imported groupId, so we can omit it.
Besides, if ne version is provided, nuts will also auto-detect the best version to execute. If the application is already installed, the version you choose to install will be resolved. If you have not installed any, obviously, the most recent version will be detected for you.

### Artifact Installation
Any java application can be run using nuts buts it has to be installed. If you try to run the application before installing it, you will be prompted to confirm.
To install our favorite application here we could have issued :
```bash
  nuts install netbeans-launcher
```
But as we have tried to run the application first, it has bean installed for us (after confirmation).

### Multiple Artifact version Installation
One of the key features of nuts is the ability to install multiple versions of any application.
We can for instance type :
```bash
  nuts install netbeans-launcher#1.2.1
  # then
  nuts install netbeans-launcher#1.2.0
```
Now we have two versions installed, the last one always the default one.
you can run either, using it's version
```bash
  nuts netbeans-launcher#1.2.1 &
  # and
  nuts netbeans-launcher#1.2.0 &
```
If you want to switch back version 1.2.1 you just have to re-install it . Dont worry, no file will be downloaded again, nuts will detect that the version is not marked as default and will switch it to.

### Searching artifacts
Now lets take a look at installed artifacts. We will type :
```bash
  nuts search --installed
```
This will list all installed artifacts. We can get a better listing using long format :
```bash
  nuts search --installed -l
```
you will see some thing like

```
I-X 2019-08-21 04:54:22.951 anonymous vpc-public-maven net.vpc.app:netbeans-launcher#1.2.0
i-X 2019-08-21 04:54:05.196 anonymous vpc-public-maven net.vpc.app:netbeans-launcher#1.2.1
```
the first wok here is a status work that help getting zipped information of the artifact. the 'I' stands for 'installed and default' whereas, 'i' is simply 'installed'. The 'X' stands for 'executable application', where 'x' is simply 'executable'. Roughly executable applications are executables aware of (or depends on) nuts, as they provide a special api that help nuts to get more information and more features for the application. As an example, executable applications have special OnInstall and OnUninstall hooks called by nuts.

### Running local jar file with its dependencies
Let's suppose that my-app.jar is a maven created jar (contains META-INF/maven files) with a number of dependencies. Nuts 
is able to download on the fly needed dependencies, detect the Main class (no need for MANIFEST.MF) and run the 
application. If more than one class have been detected with main method, nuts will ask for the current class to run.

You also may run a local file, nuts will behave as if the app is installed (in the given path, an no need to invoke install command). Local files are detected if they are denoted by a valid path (containing '/' or '\' depending on the underlying operating system).
Dependencies will be downloaded as well (and cached in the workspace ~/.config/nuts/default-workspace)

```bash
nuts ./my-app.jar some-argument-of-my-app
```
If you need to pass JVM arguments you have to prefix them with "--nuts" so if you want to fix maximum heap size use 
--nuts-Xmx2G instead of -Xmx2G

```bash
nuts ./my-app.jar --nuts-Xms1G --nuts-Xmx2G some-argument-1-of-my-app some-argument-1-of-my-app
```

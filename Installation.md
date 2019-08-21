## Nuts Version 0.5.7
### Download Latest stable version
Nuts 0.5.7 version can be downloaded directly from maven repository or by following this link : [nuts-0.5.7.jar](https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar) for Linux,Windows,iOS, and all Java enabled Operating systems.
+ On Unix/Linux platforms you may use :
    + using **wget**
        ```
        wget https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar
        ```
    + or using **curl**
        ```
        curl https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar > nuts-0.5.7.jar 
        ```

## Requirements
Java Runtime Environment (JRE) or Java Development Kit (JDK) version 8 or later

### Check nuts installation
You have the `nuts-0-5-7.jar` (or any `nuts-xyz.jar` file version) ? **nuts** is already **installed**! as far as you have a valid Java JRE 8 (or later) version. Just check if it is well running by displaying _nuts_ version.
```bash
java -jar nuts-0.5.7.jar --version
```
When running nuts for the first time, you will be asked for confirmation to install extra companion tools such as ndi and nadmin. It is recommended to accept as shown in the following. You will need to restart console/terminal for nuts command to become available in your PATH.

```bash
# java -jar nuts-0.5.7.jar
Would you like to install recommended companion tools (default is y, accepts y, n) ? : y
    _   __      __       
   / | / /_  __/ /______   Network Updatable Things Services
  /  |/ / / / / __/ ___/   The Open Source Package Manager for Java (TM)
 / /|  / /_/ / /_(__  )    and other Things ... by vpc
/_/ |_/\__,_/\__/____/     http://github.com/thevpc/nuts
    version 0.5.7.0

SYNOPSIS:
nuts [Nuts Options]... <command> <args> ...

For Help, type nuts help
```
Lastly, we should check for nuts available updates :
```bash
nuts update
```

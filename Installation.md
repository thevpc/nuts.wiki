## Nuts Version 0.5.5
### Download nuts 
Nuts 0.5.5 version can be downloaded directly from maven repository or by following this link : [nuts-0.5.5.jar](https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.5/nuts-0.5.5.jar)

if you are on a linux/unix console system you can issue this command (assuming wget is installed, if not and you are not allowed to install it check [this](https://unix.stackexchange.com/questions/83926/how-to-download-a-file-using-just-bash-and-nothing-else-no-curl-wget-perl-et) ): 
```bash
wget https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.5/nuts-0.5.5.jar
```
### Check nuts installation
You have the `nuts-0-5-5.jar` (or any `nuts-xyz.jar` file version) ? **nuts** is already **installed**! as far as you have a valid Java JRE 8 (or later) version. Just check if it is well running by displaying _nuts_ version.
```bash
java -jar nuts-0.5.5.jar --version
```
When running nuts for the first time, you will be asked for confirmation to install extra companion tools such as ndi and nadmin. It is recommended to accept as shown in the following. You will need to restart console/terminal for nuts command to become available in your PATH.

```bash
# java -jar nuts-0.5.5.jar
Would you like to install recommended companion tools (default is y, accepts y, n) ? : y
    _   __      __       
   / | / /_  __/ /______   Network Updatable Things Services
  /  |/ / / / / __/ ___/   The Open Source Package Manager for Java (TM)
 / /|  / /_/ / /_(__  )    and other Things ... by vpc
/_/ |_/\__,_/\__/____/     http://github.com/thevpc/nuts
    version 0.5.5.0

SYNOPSIS:
nuts [Nuts Options]... <command> <args> ...

For Help, type nuts help
```
Lastly, we should check for nuts available updates :
```bash
nuts update
```

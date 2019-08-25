## Nuts Version 0.5.7
### Download Latest stable version
Nuts 0.5.7 version can be downloaded directly from maven repository or by following this link : [nuts-0.5.7.jar](https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar) for Linux,Windows,iOS, and all Java enabled Operating systems.
+ On Unix/Linux platforms you may use :
    + using **wget**
        ```
        wget https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar
        ```
    + or **curl**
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

Yous should then see some log like the following :

![install-log-example](https://github.com/thevpc/nuts/blob/master/docs/install-log-example.png)

Lastly, we should check for nuts available updates :
```bash
nuts update
```

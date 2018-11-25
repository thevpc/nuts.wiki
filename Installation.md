## Nuts Version 0.5.0
### Download nuts 
Nuts 0.5.0 version can be downloaded directly from maven repository or by following this link : [nuts-0.5.0.jar](https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.0/nuts-0.5.0.jar)

if you are on a linux/unix console system you can issue this command (assuming wget is installed, if not and you are not allowed to install it check [this](https://unix.stackexchange.com/questions/83926/how-to-download-a-file-using-just-bash-and-nothing-else-no-curl-wget-perl-et) ): 
```bash
wget https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/nuts/nuts/0.5.0/nuts-0.5.0.jar
```
### Check nuts installation
You have the `nuts.jar` (or any `nuts-0-5-0.jar` file version) ? _nuts_ is already **installed**! just check if it is well running by displaying _nuts_ version. (we will assume that jar file is named `nuts.jar`)
```bash
java -jar nuts.jar --version
```

Now we would recommend that you create companion scripts so that _nuts_ is ways more simple to use : 

```bash
java -jar nuts.jar ndi install nuts nsh ndi
```
Actually this will create three scrips under $HOME/bin to enable using a one word command
to run `nuts` (the tool), `nsh` (Nuts Shell : the companion bash like interpreter implementation) and `ndi`
(Nuts Desktop Integration : a tool to create companion script files)

Lastly, we should check for nuts available updates :
```bash
nuts --update
```

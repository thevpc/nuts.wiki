## Nuts Version 0.5.0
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

# First example
Lets consider we are willing to use the all famous Tomcat Web Server. Nuts can make 
it very simply to download it, install-it, create adequate configuration files 
(catalina base) and start the server using ONE SINGLE command : 

```bash
nuts tomcat start
```
Actually, this command will check if the the nuts 'tomcat' is installed, and if not it 
will fetch it (download), install it (decompress the zip and create adequate config files).
This is quite interesting when you want to have multiple instances of running Tomcats.

You may want to shutdown the process using the following command :
 
```bash
nuts tomcat start
```

Derby database also is supported, and you may want to install and run it using :
Start Derby 
```bash
nuts derby start
```

You'd be interested any time to update derby toolbox, you just need to 

```bash
nuts update derby
```

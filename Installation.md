## Nuts Version 0.5.7
## Download Latest stable version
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

## Installation
You have the `nuts-0-5-7.jar` (or any `nuts-xyz.jar` file version) ? **nuts** is already **installed**! as far as you have a valid Java JRE 8 (or later) version. Just check if it is well running welcome command.
```bash
java -jar nuts-0.5.7.jar
```
Yous should then see some log like the following :

![install-log-example](https://github.com/thevpc/nuts/blob/master/docs/install-log-example.png)

As you can see, installation upon first launch, will also trigger installation of other optional programs called "companion tools".
Actually they are recommended helpful tools :
  + **ndi** which stands for __Nuts Desktop Integration__ that helps configuring the desktop to better 
    interact with nuts by for instance creating shortcuts.
  + **nsh** which stands for __Nuts Shell__ , a bash compatible shel implementation program
  + **nadmin** and administration tool for **nuts** 

You will need to restart console/terminal for nuts command to become available in your PATH.

### Unix-Like Systems (Linux,MacOS,Unix)
Unix-like Systems installation is based on bash shell. First launch will configure "~/.bashrc" so that **nuts** and other companion tool commands will be 
available in any future terminal instance.
Using nuts on unix-like system should be seamless. A simple bash terminal (MacOs Terminal App, Gnome Terminal, KDE Konsole,...) is already a nuts-aware terminal.

All Linux versions and distributions should work with or without XWindow (or equivalent). Graphical system is required only if you plan to run a 
gui application using **nuts**.
All tests where performed on OpenSuse Tumbleweed.

### Windows Systems
On Windows systems, first launch will create a new Nuts Menu (under Programs) and a couple of Desktop shortcuts to launch a configured command terminal.
  + **nuts-cmd-0.5.7** : this shortcut will open a preconfigured command terminal. **nuts** command will be available as well as several nuts companion tools installed by **ndi** by default
  + **nuts-cmd**       : this shortcut will point to the last installed nuts version, here 0.5.7  

Any of these shortcuts will launch a nuts-aware terminal.

Supported Windows systems include Window 7 and later.

## Test Installation
To test installation the simplest way is to open a nuts-aware terminal and type : 

```
nuts --version
```

It should show a result in the format : nuts-api-version/nuts-impl-version

```
0.5.7/0.5.7.0
```

Lastly, we should check for nuts available updates :
```bash
nuts update
```

## Run a command

To run a command using **nuts** just type

```
nuts <command>
```

Several commands are available, and you still be able to run any java and non java applications. More info in the Nuts official [wiki](https://github.com/thevpc/nuts/wiki) .


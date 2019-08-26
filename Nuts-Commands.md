# Nuts Commands
Nuts supports multiple types of commands (internal , external and system commands), multiple types of execution (embedded, spawn, and system execution) and multiple modes of execution (effective, dry).

## 1. Command Types
## 1.1 Internal Commands
### 1.1.1 welcome command
This command does absolutely nothing but showing this message
```
    _   __      __       
   / | / /_  __/ /______   Network Updatable Things Services
  /  |/ / / / / __/ ___/   The Open Source Package Manager for Java (TM)
 / /|  / /_/ / /_(__  )    and other Things ... by vpc
/_/ |_/\__,_/\__/____/     http://github.com/thevpc/nuts
    version 0.5.7.0


SYNOPSIS:
nuts [<options>]... <command> <args> ...

For Help, type nuts help
```
#### 1.1.2 help command
This command, as you should have guessed, show. help manual of your favorite command or of nuts it self.
```
me@linux:~> nuts help version
version :
nuts version
nuts --version
nuts -version
nuts -v
      show version and exit
...
```
will show help of the **version** command.

Usually, all nuts commands support the '--help' option command that should also show this very same help.
So the latter command is equivalent to 
```
me@linux:~> nuts version --help
```
#### 1.1.3 version command
This command will show **nuts** version. It is helpful to note that **nuts** has a couple of components : api and impl.
api is the **nuts** bootstrap jar (actually nuts-*.jar, <300Ko of size) that contains only the minimum code to use nuts and to download the full implementation (1.5Mo of size) : impl component. Usually, the implementation version starts with the api version but this should be no rule.
```
me@linux:~> nuts version
0.5.7/0.5.7.0
```
Here the **version** command show api version (0.5.7) and the impl version (0.5.7.0)

#### 1.1.4 info command
**info** command is a more verbose command than version. It shows a lot of other **nuts** properties that describe the booted workspace, such as the workspace name, the store locations (artifacts, caches, ....)
```
me@linux:~> nuts info
name                     = default-workspace
nuts-api-version         = 0.5.7
nuts-api-id              = net.vpc.app.nuts:nuts#0.5.7
nuts-runtime-id          = net.vpc.app.nuts:nuts-core#0.5.7.0
nuts-runtime-path        = ~/.cache/nuts/default-workspace/boot/net/vpc/app/nuts/nuts-core/0.5.7.0/nuts-core-0.5.7.0.jar;~/.cache/nuts/default-workspace/boot/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar;~/.cache/nuts/default-workspace/boot/com/google/code/gson/gson/2.8.5/gson-2.8.5.jar;~/.cache/nuts/default-workspace/boot/org/fusesource/jansi/jansi/1.17.1/jansi-1.17.1.jar
nuts-workspace-id        = 99b73002-804d-4e4c-9a13-f57ac1f40b3d
nuts-store-layout        = linux
nuts-store-strategy      = exploded
nuts-repo-store-strategy = exploded
nuts-global              = false
nuts-workspace           = ~/.config/nuts/default-workspace
nuts-workspace-apps      = ~/.local/share/nuts/apps/default-workspace
nuts-workspace-config    = ~/.config/nuts/default-workspace/config
nuts-workspace-var       = ~/.local/share/nuts/var/default-workspace
nuts-workspace-log       = ~/.local/log/nuts/default-workspace
nuts-workspace-temp      = ~/nuts/default-workspace
nuts-workspace-cache     = ~/.cache/nuts/default-workspace
nuts-workspace-lib       = ~/.local/share/nuts/lib/default-workspace
nuts-workspace-run       = /run/user/1000/nuts/default-workspace
nuts-open-mode           = open-or-create
nuts-secure              = false
nuts-gui                 = false
nuts-inherited           = false
nuts-recover             = false
nuts-reset               = false
nuts-debug               = false
nuts-trace               = true
nuts-read-only           = false
nuts-skip-companions     = false
nuts-skip-welcome        = false
java-version             = 1.8.0_222
platform                 = java#1.8.0_222
java-home                = /usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre
java-executable          = /usr/lib64/jvm/java-1.8.0-openjdk-1.8.0/jre/bin/java
java-classpath           = ~/.m2/repository/net/vpc/app/nuts/nuts/0.5.7/nuts-0.5.7.jar
java-library-path        = /usr/java/packages/lib/amd64:/usr/lib64:/lib64:/lib:/usr/lib
os-name                  = linux#4.12.14-lp151.28.13-default
os-family                = linux
os-dist                  = opensuse-leap#15.1
os-arch                  = x86_64
user-name                = me
user-home                = /home/me
user-dir                 = /home/me
command-line-long        = --color=system --trace --open-or-create --exec info
command-line-short       = -t info
inherited                = false
inherited-nuts-boot-args = 
inherited-nuts-args      = 
creation-started         = 2019-08-26 00:02:10.903
creation-finished        = 2019-08-26 00:02:11.223
creation-within          = 320ms
repositories-count       = 5
```

#### 1.1.5 license command
**license** command shows license of **nuts** and exits. **nuts** adopts GNU General Public License v3 which is quite permissive.
```
me@linux:~> nuts license
    _   __      __       
   / | / /_  __/ /______   Network Updatable Things Services
  /  |/ / / / / __/ ___/   The Open Source Package Manager for Java (TM)
 / /|  / /_/ / /_(__  )    and other Things ... by vpc
/_/ |_/\__,_/\__/____/     http://github.com/thevpc/nuts
    version 0.5.7.0



 Is a new Open Source Package Manager to help install packages
 and libraries for runtime execution. Nuts is the ultimate companion for
 maven (and other build managers) as it helps installing all package
 dependencies at runtime. Nuts is not tied to java and is a good choice
 to share shell scripts and other 'Things' . It is based on an extensible
 architecture to help supporting a large range of sub managers / repositories.
 
 Copyright (C) 2016-2019 Taha BEN SALAH
 
 This program is free software; you can redistribute it and/or modify
 it under the terms of the GNU General Public License as published by
 the Free Software Foundation; either version 3 of the License, or
 (at your option) any later version.
```

#### 1.1.6 exec and which commands
**exec** command runs another command and **which** command does a dry run of it.

When one types
```
nuts netbeans-command
```
it is actually equivalent to
```
nuts exec netbeans-command
```
What is helpful with **exec** is that it permits passing extra parameters to application executors. In **nuts**, an application executor is an artifact that can be used to run other artifacts. For instance **nsh**, which is a **nuts** companion, is an executor for all "*.nsh" artifacts (yest script files are artifacts too). Some executors are specially handled such as "java" executor that is used to run all jars and basically all java based artifacts. Java executor for instance supports all java standard vm option arguments
```
me@linux:~> nuts exec -Xmx1G netbeans-launcher
```
Here we pass -Xmx1G option argument to java executor because __netbeans-launcher__ will be resolved as a java based artifact.
For what concerns **which** command, it does not really execute the command, it just resolves the command execution
```
me@linux:~> nuts which version ls
version : internal command 
ls : nuts alias (owner maven-local://net.vpc.app.nuts.toolbox:nsh#0.5.7.0 ) : maven-local://net.vpc.app.nuts.toolbox:nsh#0.5.7.0 -c ls
```
Here **which** returns that **version** is an internal command while **ls** is an alias to an artifact based command (nsh -c ls) which is called a "nuts alias". As you can see, ls is actually a sub command of nsh artifact.

### install and uninstall commands
A part from URL and path based executions, an artifact should be installed to be run. Installation can be auto fired when you first execute the artifact (you will be prompted to install the artifact) or manually using the **install** command. Note that when you run directly a jar file as a path or url, the artifact will not be installed!
to install an application just type
```
nuts install <your-artifact-query-here>
```
For example
```
nuts install net.vpc.app:netbeans-launcher#1.2.2
```
you may use any artifact query (see search command section) to install a command.
```
nuts install net.vpc.app:netbeans-*
```
if the artifact is already installed, you should use the force flag (--force)
```
nuts install net.vpc.app:netbeans-launcher#1.2.2
#this second time we have to force install
nuts install -- force net.vpc.app:netbeans-launcher#1.2.2
```
One exception is when you want to switch between multiple versions installed to set the default one, you can omit the --force flag. Actually, when multiple version of the same artifact are installed all of them are executable directly by specifying the right version. When you specify no version, the default one is selected for you. And to make is simple, the default one is the last one you ran an install command for it.

```
me@linux:~> nuts install net.vpc.app:netbeans-launcher#1.2.2
me@linux:~> nuts netbeans-launcher
1.2.2
me@linux:~> nuts install net.vpc.app:netbeans-launcher#1.2.1
me@linux:~> nuts netbeans-launcher
1.2.1
me@linux:~> nuts install net.vpc.app:netbeans-launcher#1.2.2
1.2.2
```
You can find all installed artifacts using 'nuts search --installed' command

### 1.1.7 search command
Artifact can be in multiple states. they can be 
 + 'unavailable' if no registered repository can serve that artifact
 + 'available' if there is at least one repository that can serve that artifact
 + 'fetched' if there is a repository that can serve the artifact from local machine. This happens either if the repository is a local one (for instance a folder repository) or the repository has already downloaded and cached the artifact
 + 'installed' if the artifact is fetched and installed in the the machine.
 + 'installed default' if the artifact is installed and marked as default

To search for these artifacts status you will use the appropriate option flag with an artifact query.
An artifact query is a generalization of an artifact id where you may use wild cards and version intervals in it.
These are some examples of artifact queries.
```
# all artifacts that start with netbeans, whatever groupId they belong to
# nuts search netbeans*

# all artifacts that start with netbeans, whatever groupId they belong to. same as the latter.
# nuts search *:netbeans*

# all artifacts in the net.vpc.app groupId
# nuts search net.vpc.*:*

# all artifacts in the net.vpc.* groupId which includes all of net.vpc.app and net.vpc.app.example for instance.
# nuts search net.vpc.*:*

# all artifacts that start with netbeans and is available for windows operating system in x86_64 architecture
# nuts search netbeans*?os=windows&arch=x86_64

# all netbeans launcher version that are greater than 1.2.0 (excluding 1.2.0)
# nuts search netbeans-launcher#]1.2.0,[

# all netbeans launcher version that are greater than 1.2.0 (including 1.2.0)
# nuts search netbeans-launcher#[1.2.0,[

```
You can then use the these flags to tighten your search :
 + --installed (or -i) : search only for installed artifacts
 + --local     : search only for fetched artifacts
 + --remote    : search only for non fetched artifacts
 + --online    : search in installed then in local then in remote, stop when you first find a result.
 + --anywhere  (or -a) : search in installed and local and remote, return all results.

You can also change the output layout using --long (or -l) flag
```
me@linux:~> nuts search -i -l
I-X 2019-08-26 09:53:53.141 anonymous vpc-public-maven net.vpc.app:netbeans-launcher#1.2.1
IcX 2019-08-24 11:05:49.591 admin     maven-local      net.vpc.app.nuts.toolbox:nsh#0.5.7.0
IcX 2019-08-24 11:05:58.143 admin     maven-local      net.vpc.app.nuts.toolbox:ndi#0.5.7.0
IcX 2019-08-24 11:05:49.927 admin     maven-local      net.vpc.app.nuts.toolbox:nadmin#0.5.7.0
I-x 2019-08-26 09:50:03.423 anonymous vpc-public-maven net.vpc.app:kifkif#1.3.3
```
you can even change the output format 
```
me@linux:~> nuts search -i -l --json
```
```json
[
{
  "id": "vpc-public-maven://net.vpc.app:netbeans-launcher#1.2.1",
  "descriptor": {
    "id": "net.vpc.app:netbeans-launcher#1.2.1",
    "parents": [],
    "packaging": "jar",
    "executable": true,
    ...
  }
 }
]
```
Indeed, all of **nuts** commands support the following formats : **plain**, **json**, **xml**, **table** and **tree** because **nuts** adds support to multi format output by default. You can switch to any of them for any command by adding the right option in **nuts** (typically --plain, --json, --xml, --table and --tree). I know this is awesome!.

**search** is a very versatile command, you are welcome to run "nuts search --help" to get more information.

### 1.1.8 fetch command
**fetch** command is used to download content of an artifact when you exactly know of it's nuts long id (which is required). This will download a cached version of the artifact in the local machine (the artifact passes to 'fetched' status)
```
me@linux:~> nuts fetch net.vpc.app:netbeans-launcher#1.2.2
```
### update and check-updates commands
### deploy and push commands

#### 1.2 External Commands
External commands are commands that will invoke another artifact. for instance
```
nuts netbeans-command
```
is running an external command which is net.vpc.app:netbeans-launcher#1.2.2 artifact.

#### 1.2 External Files & URLs
You can run any jar file using **nuts** as far as it fulfills two points : the files must contain a supported descriptor (if it is compiled with maven, it already has the supported descriptor) and the file should be typed as a path (it must contain a '/' or '\' separator)

```
wget -N https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/netbeans-launcher/1.2.2/netbeans-launcher-1.2.2.jar
nuts ./netbeans-launcher-1.2.2.jar
```
You can even run a remove file using its url format :

```
nuts https://github.com/thevpc/vpc-public-maven/raw/master/net/vpc/app/netbeans-launcher/1.2.2/netbeans-launcher-1.2.2.jar
```

## 2. Execution types
### 2.1 spawn
This is the default execution type where any external command will spawn a new process to execute within.
Internal commands are not affected by this mode and are executed, always, in the current vm process (with embedded type).
```
me@linux:~> nuts --spawn ls
```
### 2.2 embedded
In this type the command will try not to spawn a new process but load in the current vm the commmand to run (as far as it is a java command)
```
me@linux:~> nuts --embedded ls
```
### 2.3 syscall
In this type, the command execution is delegated to the underlying operating system end hence will also swan a new process.
```
me@linux:~> nuts --syscall ls
```

## 3 Execution modes
### 3.1 effective execution
This is the default execution mode where the command is really and effectively ran.
### 3.2 dry execution
In this mode, the command will be ran in dry mode with no side effects which implies a "simulation" of the execution.
```
me@linux:~> nuts --dry version
[dry] internal version 
```



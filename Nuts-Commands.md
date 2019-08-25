# Nuts Commands
Nuts supports multiple types of commands :  internal commands, alias commands and system commands

## 1. Internal Commands
### 1.1 welcome command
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
### 1.2 help command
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
will show help of the command 'version'.

Usually, all nuts commands support the '--help' option command that should also show this very same help.
So the latter command is equivalent to 
```
me@linux:~> nuts version --help
```
### 1.3 version command
This command will show nuts version. It is helpful to note that nuts has a couple of components : api and impl.
api is the nuts bootstrap jar (actually nuts-*.jar, <300Ko of size) that contains only the minimum code to use nuts and to download the full implementation (1.5Mo of size) : impl component. Usually, the implementation version starts with the api version but this should be no rule.
```
me@linux:~> nuts version
0.5.7/0.5.7.0
```
Here the version command show api version (0.5.7) and the impl version (0.5.7.0)

### 1.4 info command
info command is a more verbose command than version. It shows a lot of other nuts properties that describe the booted workspace, such as the workspace name, the store locations (artifacts, caches, ....)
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

### 1.5 license command
License command show license of nuts and exits. nuts adopts GNU General Public License v3 which is quite permissive.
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

### exec and which commands
### install and uninstall commands
### search and fetch command
### update and check-updates commands
### deploy and push commands

## Alias Commands
## Execution types
### spawn
### embedded
### syscall


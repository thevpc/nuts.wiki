<pre>
    _   __      __        
   / | / /_  __/ /______    
  /  |/ / / / / __/ ___/   
 / /|  / /_/ / /_(__  )    
/_/ |_/\__,_/\__/____/   version 0.5.x
</pre>

nuts stands for **Network Updatable Things Services** tool. It is a simple tool  for managing remote
artifacts, installing these  artifacts to the current machine and executing such  artifacts on need.
Each managed package  is also called a **nuts** which  is a **Network Updatable Thing Service** .
Nuts artifacts are  stored  into repositories. A  **repository**  may be local for  storing local Nuts
or remote for accessing  remote artifacts (good examples  are  remote maven  repositories). It may
also be a proxy repository so that remote artifacts are fetched and cached locally to save network
resources.
One manages a set of repositories called a  workspace. Managed **nuts**  (artifacts)  have descriptors
that depicts dependencies between them. This dependency is seamlessly handled by  **nuts**  (tool) to
resolve and download on-need dependencies over the wire.

**nuts** is a swiss army knife tool as it acts like (and supports) **maven** build tool to have an abstract
view of the the  artifacts dependency and like  **npm**, **pip** or **zypper/apt-get**  package manager tools  
to  install and uninstall artifacts allowing multiple versions of the very same artifact to  be installed.

## COMMON VERBS:

+ deploy,undeploy   : manage artifacts (package installers) on the local repositories
+ install,uninstall : install/uninstall a package (using its fetched/deployed installer)
+ update            : update a package (using its fetched/deployed installer)
+ fetch,push        : download from, upload to remote repositories
+ search            : search for existing/installable artifacts

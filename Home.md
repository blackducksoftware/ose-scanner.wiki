# ose-scanner

The ose-scanner provides integration between Black Duck Hub and OpenShift v3. Three components are part of the solution, and each has an independent make file.

# Components

## <a name="controller"></a>Controller

The controller operates as a service. It has three core functional elements and forms the main integration point with OpenShift. The controller executes within the OpenShift master role. At startup, the controller first enumerates all Docker images present in the target OpenShift environment. Those images are queued for scanning by [hub_scanner](#hub_scanner) docker images. The controller currently will process up to five concurrent scans. Once image enumeration completes, the controller monitors for new images and as they are created, these new images are queued for for the [hub_scanner](#hub_scanner)

## <a name="hub_scanner"></a>Hub Scanner

The hub_scanner is a Docker image responsible for extracting the Docker image layers from a Docker image and invoking a Hub scan engine. The version of the Hub scan engine is compiled in during the Docker image creation, but if the Hub server is running a newer version, the scan engine will automatically update to the newer version. Note that in production systems, the hub_scanner Docker image should be updated whenever the Hub server is updated. Doing so will ensure the hub_scanner operates at peak efficiency.

## <a name="notification"></a>Notifications

Hub notifications are sent to the notification service. The notification contains an indication of the policy state for the named Docker image. 

# Compilation Setup

Building ose-scanner is fairly straight forward, but there are a few pre-requisites which are detailed on the [compilation](https://github.com/blackducksoftware/ose-scanner/wiki/Compiling) page.

# Contributing
We accept pull requests! When contributing to this project, please ensure that all changes have been verified using ```govet``` and formatted per ```gofmt```.

# Installation and Execution

At present no release artifacts have been produced which means you're going to need to start by compiling this project. Once you've successfully compiled, it's time to install. The [installation and execution](https://github.com/blackducksoftware/ose-scanner/wiki/Installation-and-Execution) instructions provide both details on how to get the binaries in the correct location and parameters you'll need to use. Of course you will need a Black Duck Hub instance for any of this to work.

# Debugging

If you are experiencing problems, either during compilation, or runtime, please see if these [debugging steps](https://github.com/blackducksoftware/ose-scanner/wiki/Debugging) help






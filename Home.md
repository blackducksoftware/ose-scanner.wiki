# ose-scanner

The ose-scanner provides integration between Black Duck Hub and OpenShift v3. Three components are part of the solution, and each has an independent make file.

# Components

## <a name="arbiter"></a>Arbiter
The ```arbiter``` operates as a singleton replica. This is one of three requisite containers in the solution. The arbiter's role is to first update any security annotations created during scans and second to ensure duplicate scans aren't performed. The arbiter currently limits the number of concurrent Hub scans to seven.

## <a name="controller"></a>Controller

The controller operates as a daemon set. It has three core functional elements and forms the main integration point with OpenShift. The controller executes within the OpenShift master role. At startup, the controller first enumerates all Docker images present in the target OpenShift environment on the specific node. Those images are queued for scanning by [hub_scanner](#hub_scanner) docker images. The controller will process concurrent scans as ```workers```. Once image enumeration completes, the controller monitors for new images and as they are created, these new images are queued for the [hub_scanner](#hub_scanner)

## <a name="hub_scanner"></a>Hub Scanner

The hub_scanner is a Docker image responsible for extracting the Docker image layers from a Docker image and invoking a Hub scan engine. The version of the Hub scan engine is compiled in during the Docker image creation, but if the Hub server is running a newer version, the scan engine will automatically update to the newer version. Note that in production systems, the hub_scanner Docker image should be updated whenever the Hub server is updated. Doing so will ensure the hub_scanner operates at peak efficiency.

## <a name="notification"></a>Notifications

Hub notifications are sent to the [hub_arbiter](#hub_arbiter) service. The notification contains an indication of the policy state for the named Docker image. 

# Compilation Setup

Building ose-scanner is fairly straight forward, but there are a few pre-requisites which are detailed on the [compilation](https://github.com/blackducksoftware/ose-scanner/wiki/Compiling) page.

For most developers, you will want to have a ```tar-build```. To create one, type ```make tar-build -e BDS_VER=version``` where version is the Hub scan client version you've installed. This will then create a tar which includes an installer. Copy the tar to your OpenShift cluster, extract it, and install it. You can now test your changes.

# Contributing
We accept pull requests! When contributing to this project, please ensure that all changes have been verified using ```go vet``` and formatted per ```go fmt```. This can be done using ```make vet``` within the project. 

Please note that PRs which change code (as opposed to readme/docs) and which lack information related to the OpenShift and Hub versions tested against will take longer to approve. 

# Installation and Execution

Installation of the ose_scanner is done via tar. The release qualified tar can be obtained from Black Duck. If you have a Black Duck Hub, you can compile the system and create your tar. Installation is as simple as extracting the contents of the tar, and running the installation script from either an OpenShift master node or from a Linux host with the OpenShift CLI present. The [installation and execution](https://github.com/blackducksoftware/ose-scanner/wiki/Installation-and-Execution) instructions provide both details on how to get the binaries in the correct location and parameters you'll need to use. Of course, you will need a Black Duck Hub instance for any of this to work.

# Debugging

If you are experiencing problems, either during compilation, or runtime, please see if these [debugging steps](https://github.com/blackducksoftware/ose-scanner/wiki/Debugging) help






# Compilation Prerequisites

In order to successfully compile and use this project, you will need an environment having the following items.

## Build Environment
The build server requires **Golang** and **Docker**.

### Golang

The OpsSight Connector is written primarily in [Golang](https://golang.org/doc/code.html) (Go). Go programs are generally compiled within workspaces. Follow [these instructions](https://golang.org/doc/install) and install Golang on your system. The minimum supported Golang version is 1.6.

### Docker

The build process assumes you have Docker installed. For Linux, install Docker using your local package manager. If you're using a Mac, then you'll want to follow the [Docker for Mac](https://docs.docker.com/engine/installation/mac/) instructions.

## Black Duck Hub and Orchestration Cluster requirements

To build the OpsSight Connector, you will need to have a local copy of the Hub scan engine from a **Black Duck Hub** instance. To obtain the correct version of the scan engine, login to the Hub server. Then click on your name in the upper right corner and select "Tools". Under the Hub Scanner section, you'll find the Linux scanner. Download it and save it to the ``ose-scanner\scanner\hub_scanner`` directory using the file format of ``scan.cli-[dotted-version].zip``. For Hub version 4.4.0, this would become ``scan.cli-4.4.0.zip``, and you need only substitute the version of your Hub server to get things right. The version is also required to match the components, and for that you'll want to modify the Makefile and update the BDS_SCANNER to match your version.

You will also, of course, need an operational OpenShift or Kubernetes environment.

Please see the [OpsSight Connector Installation Guide](https://blackducksoftware.atlassian.net/wiki/spaces/INTDOCS/pages/65503233/Black+Duck+OpsSight+for+OpenShift+Installation+Guide) for information about supported versions of the Black Duck Hub, OpenShift and Kubernetes.

# Setting up the workspace and building

Pick a workspace dir for this project. For example ~/work.  Next, set the GOPATH, then make other directories within it.

```
export GOPATH=~/work
cd $GOPATH
mkdir bin
mkdir pkg
mkdir src
cd src
git clone https://github.com/blackducksoftware/ose-scanner.git
cd ose-scanner
make
```

For most developers, you will want to have a ``tar-build``. To create one, type ``make tar-build -e BDS_VER=version`` where version is the Hub scan client version you've installed. In the release directory, this will then create a tar that includes an installer. Copy the tar to your OpenShift or Kubernetes cluster, extract it, and install it. You can now test your changes. 

# Contributing
For guidance about contributing to this project, see the [README](https://github.com/blackducksoftware/ose-scanner).

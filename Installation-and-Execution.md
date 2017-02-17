# Installation

To install the components of this integration, build them and then copy the contents of the ```output``` directory to your OpenShift cluster manager. Then import the containers on the OpenShift master node.

```
docker load < ./hub_ose_scanner.tar
docker load < ./hub_ose_controller.tar
```

# Execution

Note: There is a known permissions issue with the ```hub_ose_controller```. Until that is resolved, please use the ```controller``` syntax below. Obtain the ```controller``` executable from the ```output``` directory and copy it to the OpenShift cluster master.

## Parameters

* scanner 	Specifies the Docker image ID for the ```hub_ose_scanner```. While it is possible to use the Docker name with tag, specifying the image ID is more reliable.
* h 		Specifies the hostname of the Black Duck Hub instance. 
* p 		Specifies the port for the Black Duck Hub instance.
* s 		Specifies the scheme (http/https) for the Black Duck Hub instance
* u			Specifies the user name for the account in the Black Duck Hub
* w			Specifies the password for the username
* workers	Specifies the number of concurrent Hub scanners. If not specified, the controller will start up to five scanners.

## Controller Syntax
The controller is run on the OpenShift master node, and requires you to login to OpenShift first.

``` ./controller --scanner [id] --h [host] --p 443 --s https --u [user] --w [[password]] --workers 2

# Tested environments
Testing has been performed using Hub versions 3.4.0 and 3.4.3 and the Red Hat OpenShift Container Development Kit for OpenShift 3.3. Earlier versions were tested against the CDK for OpenShift 3.2, but OpenShift 3.2 is no longer a supported platform.

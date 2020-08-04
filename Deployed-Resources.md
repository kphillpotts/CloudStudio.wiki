# Details about deployed Resources

Here's an overview of the deployed topology:

![topology](https://raw.githubusercontent.com/kphillpotts/CloudStudio/master/topology.png)

The following resources will be created

* Virtual Machine
* Network Interface
* Virtual Network
* VM public IP address with DNS
* Network Security group (with HTTP, SSL and OBS web socket ports opened)
* Azure Bastion
* Azure Bastion public IP address with DNS

GPU drivers are installed via NVIDIA extension for Virtual Machines. More details at https://docs.microsoft.com/en-us/azure/virtual-machines/windows/n-series-driver-setup.

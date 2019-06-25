# General considerations

In Salt there are several concepts that would match to some extent what a management board controller is. We could implement connecting to the Redfish API as a **runner**, make it just a set of **execution modules** and **state modules** to be used from a **minion**, create a **proxy** for it, or even make it a **cloud module**.

What's missing is a concept of hierarchical resources (like datacenter, network, chassis, server (physical), OS instance, virtual machine etc.

For now, creating the infrastructure for Redfish as a proxy module is probably the best we can do.

# Server credentials configuration

We'll follow the model of the ipmi module and allow configuring the credentials in a pillar or in the minion config (Will this be picked up from a proxy module as well?) and allow one-time overloading when a Salt command is run on the command line.


     redfish:
       host: {IP address or hostname}
       user: admin
       pwd: password

   

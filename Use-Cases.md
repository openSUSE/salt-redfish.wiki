# Use cases we want to cover

The ultimate goal is to have complete access from Salt to the features Redfish APIs can offer, including the most important vendor-specific extension.

But here are a few priorities to start with (WIP):

# Install a new bare metal system or cluster with just Salt

The idea is to use just Salt and a minimal http(s) endpoint to serve the image. No PXE or UEFI http boot infrastructure (DNS/DHCP/TFTP) required.

## Requires:

### Attach virtual media

Unfortunately this is currently only available through vendor extensions.

#### Salt paradigms:
* execution module
* state module

### Power management

* boot into the installation image
* trigger reboot if necessary (reboot also works from the OS).

#### Salt paradigms:
* execution module
* _state module?_

### Storage management to prepare disks etc.

1. List storage controllers
2. Get controller information
3. Get PD information
4. Create/modify/delete RAID including software RAID
5. Manage and monitor SAS/SATA/NVMe disks

# Monitor system even if OS is down

There's some overlap with monitoring that can be done from the OS (e.g. temperature readings or drive health), but Redfish can potentially do things you can't do from the OS (e.g. tell you that the main power supplies are down) or do them even if the OS has crashed.

This could be used standalone (e.g. for ad-hoc queries from the Salt CLI) or as part of a Salt to Prometheus monitoring integration.

## Requires:

### Inspect all available hardware resources (e.g. storage, compute) and their available sensors

#### Salt paradigms:

* execution module
* grains
* _mine?_

### Query sensor data for available sensors

1. Get current sensor value
2. Compare with threshold values
3. Create and capture related events
4. Take action based on event

#### Salt paradigms:

* execution module
* _mine?_
* Thinking out of the box: Server-side beacons that can fire events when a regular check has a certain result?
* if we can generate events:
  * alerting
  * self-healing via reactors

# Collect and make system properties available via Salt

For Uyuni integration, this can be extremely useful. If the properties exposed through Redfish (e.g. asset tag, serial number, SKU) become available as grains, it should be easy to add them to the Uyuni database or use them with another CMDB/asset management DB.

For scoping and pre-filling the hardware inventory, it could also be interesting to transparently create "core" grains that would usually be coming from the OS (CPU count etc.) to the extent that they are available from Redfish.

## Requires

### Inspect available hardware tree and query all available facts

#### Salt paradigms

* grains
* _execution module?_

# Firmware management

Powerful use case both for integration into Uyuni and for Salt states that fix security issues across the stack (e.g. latest CPU exploits that require firmware _and_ OS updates).

#### Salt paradigms

# grains (for installed firmware info)
# execution module (to run ad-hoc queries and enable the state module)
# state module to do declarative firmware management

1. Collect current running firmware version
2. Compare firmware version with a vendor catalog
3. Download new firmware
4. Update firmware and if required reboot

# User account management

Add/delete/modify user account

# User session management

_TBD_

1. List user sessions
2. Delete/modify user session

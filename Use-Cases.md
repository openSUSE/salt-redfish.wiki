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


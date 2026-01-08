### Description

FS Inc S3150-8T2F prior to version S3150-8T2F_2.2.0D_135103 has a hidden diagnosis mode within it's firmware accessible via a hard coded password. An attacker could use this password to gain elevated control over the device post authentication. This hidden diagnosis feature grants access to a wide range of low level control functions on the device.

### Credit

* Discovered by Andy Swift
* https://github.com/SwiftSecur/S3150-8T2F-FS.com-Research/wiki/

### Affected Versions

* All versions before 2.2.0D Build 135103

### Patch Information

* At the time of writing the vendor has opted not to provide a patch for this issue. 

### Vulnerability Detail

The firmware was found to contain a hard coded password relating to a hidden diagnosis mode that offers low level control over the device by providing access to an exposed realtek shell as well as various functions for controlling settings for debugging, configuration and flash storage.

Steps To Reproduce:

1. Run: strings kernel.bin | grep -E '^[a-zA-Z0-9]+(:[a-zA-Z0-9]+){5,9}$' against an extracted firmware binary to identify strings matching the format of the hard coded password. 
2. Login to cli via SSH or Telnet using the devices default credentials: ssh -l admin 192.168.x.x
3. Run: diagnosis <hard coded password> to access diagnosis mode. 

Identifying the device password from firmware:
<img alt="image" src="https://github.com/user-attachments/assets/a8e881d1-9cde-40fd-9881-d0629180c02c" />

Using the identified password to access hidden diagnosis mode:
<img alt="image" src="https://github.com/user-attachments/assets/898895eb-a427-4b58-bad6-ee73b214c0c8" />


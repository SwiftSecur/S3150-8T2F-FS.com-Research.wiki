### Description

A stored cross-site scripting vulnerability exists in FS model S3150-8T2F switches, which allows an authenticated web interface user to bypass input filtering on user names, and stores un-sanitized HTML and Javascript on the device. Pages which then present the user name without encoding special characters will then cause the injected code to be parsed by the browsers of other users accessing the web interface.

The vulnerability was only tested and verified on the FS S3150-8T2F switch, running firmware s3150-8t2f-switch-fsos-220d_118101 and web firmware v2.2.2, so whether it exists on older versions of the firmware or other models of the hardware is unknown.

### Credit

* Discovered by Toby Moss
* [some.url](https://github.com/whitewhale-dmb/Vulnerability-Research/tree/main/CVE-2025-25625)

### Affected Versions

* All versions before 2.2.0D Build 135103

### Patch Information

* Vendor patch made publicly available for all versions > 2.2.0D Build 135103

### Vulnerability Detail

TBC
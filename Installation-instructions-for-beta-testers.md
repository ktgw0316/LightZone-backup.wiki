  - This instruction is only for Linux beta testers. If you want to install stable version, please refer [the installation instruction for stable version](https://github.com/Aries85/LightZone/wiki/LightZone-4.0.0).
  - You don't have to remove settings for stable version to install the testing version. If you have both settings for stable and testing, the newest package will always overwrite older one. For example, 4.1.0 (stable) overwrites 4.1.0~beta1 (testing). 

To read the instruction, click an icon for your distribution in http://software.opensuse.org/download/package?project=home:ktgw0316:LightZone:lightzone-testing&package=lightzone

###  Supported Distributions
* Arch Extra
* Debian: 7.0 (wheezy)
* Fedora: 20, 19, 18
* openSUSE: Factory, Tumbleweed, 13.2, 13.1, 12.3
* Ubuntu: 14.10 (utopic), 14.04 (trusty), 12.04 (precise)

### Note for Debian and Ubuntu
If LightZone fails to start with **LC_JPEGException**, run following commands as root (or `sudo`):

    apt-get install openjdk-7-jre
    update-alternatives --config java

and select the one starts from `java-7-openjdk-` to fix the problem.

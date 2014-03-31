  - This instruction is only for Linux beta testers. If you want to install stable version, please refer [the installation instruction for stable version](https://github.com/Aries85/LightZone/wiki/LightZone-4.0.0).
  - You don't have to remove settings for stable version to install the testing version. If you have both settings for stable and testing, the newest package will always overwrite older one. For example, 4.1.0 (stable) overwrites 4.1.0~beta1 (testing). 

See http://software.opensuse.org/download/package?project=home:ktgw0316:LightZone:lightzone-testing&package=lightzone

## Debian
Packages for Debian_7.0 (wheezy) and Debian_6.0 (squeeze) are available. Change first and second lines of following commands to match your version, then run as root:

    sh -c "echo 'deb http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/Debian_7.0/ ./' > /etc/apt/sources.list.d/lightzone-testing.list" 
    wget -O - http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/Debian_7.0/Release.key | apt-key add -
    apt-get update 
    apt-get install lightzone

If LightZone fails to start with **LC_JPEGException**, run following commands as root:

    apt-get install openjdk-7-jre
    update-alternatives --config java

and select java-7-openjdk-* to fix the problem.

## Ubuntu (and derivatives)
Packages for 13.10 (saucy), 13.04 (raring), 12.10 (quantal), 12.04 (precise), 11.10 (oneiric) and 10.04 (lucid) are available.
Change first and second lines of following commands to match your version:

    sudo sh -c "echo 'deb http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/xUbuntu_13.04/ ./' > /etc/apt/sources.list.d/lightzone-testing.list" 
    wget -O - http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/xUbuntu_13.04/Release.key | sudo apt-key add -
    sudo apt-get update 
    sudo apt-get install lightzone

If LightZone fails to start with **LC_JPEGException**, run following commands:

    sudo apt-get install openjdk-7-jre
    sudo update-alternatives --config java

and select java-7-openjdk-* to fix the problem.

## Fedora
Packages for Fedora_20, Fedora_19 and Fedora_18 are available. Change the first line of following commands to match your version:

    sudo yum-config-manager --add-repo http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/Fedora_20/home:ktgw0316:LightZone:lightzone-testing.repo
    sudo yum install lightzone

## OpenSUSE
Packages for openSUSE_Factory, openSUSE_Tumbleweed, openSUSE_13.1, openSUSE_12.3, and openSUSE_12.2 are available.
Change first and second lines of following commands to match your version:

    sudo rpmkeys --import http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/openSUSE_12.3/repodata/repomd.xml.key
    sudo zypper ar -f http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/openSUSE_12.3/home:ktgw0316:LightZone:lightzone-testing.repo
    sudo zypper install lightzone

## CentOS
Package for CentOS-6 is available:

    sudo yum-config-manager --add-repo http://download.opensuse.org/repositories/home:/ktgw0316:/LightZone:/lightzone-testing/CentOS_CentOS-6/home:ktgw0316:LightZone:lightzone-testing.repo
    sudo yum install lightzone
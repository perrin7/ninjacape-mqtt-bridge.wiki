So here are some steps I took to install and configure openHAB on my Raspberry pi with a ninja crust (Steps could be applied just as easily to those with a Beagleboard too!)

##1 - Install some prereqs##

We need pip to install some python pre-reqs

    sudo apt-get install python-pip
    sudo pip install pyserial
    sudo pip install paho-mqtt

We need Java (You can installed the old, v7 if you want - just replace 8 with 7)

    sudo apt-get install oracle-java8-jdk

We will also need a mqtt broker (and client)

    wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
    sudo apt-key add mosquitto-repo.gpg.key
    cd /etc/apt/sources.list.d/
    sudo wget http://repo.mosquitto.org/debian/mosquitto-wheezy.list

    sudo apt-get install mosquitto
    sudo apt-get install mosquitto-clients
    sudo mkdir /opt/openhab

##2 - Install openHAB##

    sudo mkdir /opt/openhab/
    cd /opt/openhab/

I do this because its easiest - if your worried about security, you can tighten it up later

    sudo chown -hR pi:pi /opt/openhab/

Download the required files (links are from openhab website, you can check yourself openhab.org/download)

    wget https://bintray.com/artifact/download/openhab/bin/distribution-1.7.0-addons.zip
    wget https://bintray.com/artifact/download/openhab/bin/distribution-1.7.0-runtime.zip

Unzip

    unzip distribution-1.7.0-runtime.zip

cleanup

    rm distribution-1.7.0-runtime.zip

install addons

    mv distribution-1.7.0-addons.zip addons/
    cd addons/
    unzip distribution-1.7.0-addons.zip
    rm distribution-1.7.0-addons.zip


cd /opt/openhab
cp openhab_default.cfg openhab.cfg

#3 Configure openHAB with ninja stuff#
**Configuring openhab to come**

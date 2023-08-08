Step 1- Download Artifacts https://gitlab.com/librespacefoundation/satnogs/satnogs-pi-gen/-/jobs/artifacts/2022091000/download?job=release 

You will get an artifacts.zip file with the following content:

    A Zipped image file
    An Image info file
    A SHA256 checksum file

Data integrity verification

You should verify the data integrity of the artifacts by comparing the SHA256 checksums. On Linux, run sha256sum -c sha256sums in the directory where the artifacts are downloaded and unzipped.  

Example:

$ sha256sum -c sha256sums 
2022-09-10-Raspbian-SatNOGS-master-lite.info: OK
image_2022-09-10-Raspbian-SatNOGS-master-lite.zip: OK


**Flashing** 

[Follow the usual Raspbian flashing instructions](https://www.raspberrypi.org/documentation/installation/installing-images/README.md), and boot your Raspberry Pi.

You will need to set the login password for your Pi, as well as Wifi settings and Locale settings by clicking the "Advanced" options before writing the image. 

**Getting Console Access** 

You can log in the Raspberry Pi by connecting it to a keyboard and monitor or through network via an SSH connection.
Keyboard and monitor

Once your Raspberry Pi is booted, log in with userID and password that you set during the imaging process.
Ethernet

If you are using wired Ethernet you should get connectivity right away. You just need to find the IP address of Raspberry Pi (e.g. in your router management interface). Log in with SSH using username you set during the image writing process. "pi" password "raspberry", in this example: 
$ ssh pi@192.168.1.2 
If your network supports [zeroconf](https://en.wikipedia.org/wiki/Zero-configuration_networking), then you can use the hostname of your Pi: 
$ ssh pi@raspberrypi.local 

Pre-boot wireless configuration

If neither keyboard/monitor, nor a wired Ethernet are available, you can set up a WiFi connection before boot by mounting the boot partition of the flashed SD card and editing files directly. Note your OS may mount boot partition in a different location. [Windows users have line ending problems](https://raspberrypi.stackexchange.com/questions/10251/prepare-sd-card-for-wifi-on-headless-pi#comment98121_57023). Suggested actions: 

$ $EDITOR /media/Raspbian_DESKY_2-boot/wpa_supplicant.conf 

contents: (note key_mgmt options include NONE, WPA-PSK, WPA-EAP)  

   ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
   update_config=1
   country=US
   
   network={
       ssid="NETWORK_NAME"
       psk="password"
       key_mgmt=WPA-PSK
   }

Pre-boot user creation

The latest version of Raspberry Pi OS, of which the DESKY_2 image is based on, does not have the "pi" user already upon first boot.

If you wish to login using ssh upon the first boot with the prior default username / password of "pi" / "raspberry", then:

    Create the file userconf.txt in the root of the boot partition of the uSD card.
    Its contents should be the single line:
        pi:$6$/XOZsG1X0IAbhXB0$wYZHRkvib0SUKQA3KVAxofPR.JsFAbI2NCue2znGvhRsQobVdllFXyQZ7fMSvAoyEj8MfHtkMeSZT7IRIixg01
        (the format is username:encrypted-password)

For more information about this file, see: [Raspberry Pi Documentation - Configuration - Setting up a Headless Raspberry Pi - Configuring a User](https://www.raspberrypi.com/documentation/computers/configuration.html#configuring-a-user) 

Configuration
Raspberry Pi Setup

If you used the advance settings during imaging, this step can be skipped.

Once your Raspberry Pi is booted, log in with the username you set up during the imaging process and run:

$ sudo raspi-config

You will want to be sure to do the following:

    Set a strong, unique password
    Change localization settings:
        by default the rpi locale is configured for EN-GB, change as appropriate (ie: to EN_US.UTF-8)
        set timezone (we recommend UTC so your logs match the times in Network; UTC is under the 'none of the above' submenu)
        set keyboard layout, again this is defaulting to a UK layout
        set wifi country
        expand filesystem (under the Advanced menu)
    Configure network or WiFi (see [this doc for network configuration instructions](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md))
    Finish and reboot

**Setup** 

SSH to the Raspberry Pi with userID you set during imaging password.  

Step 1 ensure the Raspberry Pi is up to date. This can be done with sudo apt update and then sudo apt upgrade 

Step 2     SSH into the system and run sudo satnogs-setup; this will bring up the configuration menu
    Set all options in Basic Configuration (see below)
    Select Apply and the Raspberry Pi will configure itself; this may take some time
    Select Back to exit 

Step 3- $ systemctl status satnogs-client to verify success, output should read 

● satnogs-client.service - SatNOGS client

  Loaded: loaded (/etc/systemd/system/satnogs-client.service; enabled; vendor preset: enabled)
  Active: active (running) since Wed 2020-03-04 19:30:56 GMT; 6min ago
Main PID: 6309 (satnogs-client)
   Tasks: 11 (limit: 2200)
  Memory: 37.9M
  CGroup: /system.slice/satnogs-client.service
          └─6309 /var/lib/satnogs/bin/python3 /var/lib/satnogs/bin/satnogs-client
 

Mar 04 19:30:56 raspberrypi systemd[1]: Started SatNOGS client.

From here proceed to the software installation for rotator controller and begin scheduling
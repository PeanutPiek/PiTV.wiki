This chapter will explain how the PiTV will installed on the Raspberry PI and which kind of Requirements you'll need.

Requirements:

  - OS with Desktop Integration (e.x. Raspbian with Gnome)
  - JRE 1.7+
  - Lirc


Installation:

[Placeholder: Raspbian with Gnome]


Now let's install the Requirements.
Firstable install the current JRE.

    sudo apt-get install openjdk-7-jre

This will install the Java Runtime Environment 7 on your Raspberry Pi. You can test the Installation with the following command Line.

    sudo java -version

Now we have to install Lirc. This can be easily done with the following command Line.

    sudo apt-get install lirc -y

For the Use of Lirc, you have also to adjust some configurations. Open the file /etc/modules and enter following lines at the end of the file.

    lirc_rpi
    lirc_dev

The last step to install Lirc is to adjust the file /etc/lirc/hardware.conf and rewrite it with the following lines.

    # /etc/lirc/hardware.conf
    #
    # Arguments which will be used when launching lircd
    LIRCD_ARGS="--uinput"
    
    #Don't start lircmd even if there seems to be a good config file
    #START_LIRCMD=false
    
    #Don't start irexec, even if a good config file seems to exist.
    #START_IREXEC=false
    
    #Try to load appropriate kernel modules
    LOAD_MODULES=true
    
    # Run "lircd --driver=help" for a list of supported drivers.
    DRIVER="default"
    # usually /dev/lirc0 is the correct setting for systems using udev
    DEVICE="/dev/lirc0"
    MODULES="lirc_rpi"
    
    # Default configuration files for your hardware if any
    LIRCD_CONF=""
    LIRCMD_CONF=""

At this point, all requirements are installed and should work correctly. Now you got to install the PiTV Application. You have to download the PiTV.jar from this Repository and put it into a folder your choice, where you want to install the Application.

    wget [Placeholder: PiTV.jar-URL]

Now you have to run the following line in the folder where you have moved the PiTV.jar

    sudo java -jar PiTV.jar --install

You can also run the Line without the --install extension. The Application will check if it is installed or not and runs the installation if needed. The installation will lead you threw thr process and will ask you some Questions for folder and IR management.

[Placeholder: Autorun PiTV]
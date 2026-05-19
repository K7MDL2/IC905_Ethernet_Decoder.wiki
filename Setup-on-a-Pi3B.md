I did new install on a Pi 3B board following these steps.  They would be the same on a Pi4B.  I created an installation script as well.  More on that below.  I suspect this will work on other models as long as the GPIO is compatible.

Connect Pi ethernet cable to mirrored port on the IC-905 VLAN switch - see other Wiki pages about this part
Optional - Connected a monitor and USB wireless keyboard to help watch setup and get my IP address.  You can get the addresses through other means such as your router's DHCP server listings.
Connected 5V power to the micro-USB port

### On the PC 

I downloaded and installed the Raspberry Pi imager tool from https://www.raspberrypi.com/software/
Plugged in a 32GB micro-SD card to the PC to write the OS image to.

Run the Pi Imager tool.   Shown here with my selections already made.

![image](https://github.com/user-attachments/assets/cd3f27be-d072-4a35-9453-a58f26970fff)

Select the Device, Raspberry Pi 3 in my case

![{7D43CB3E-D8F4-4754-BDE8-E1A5D18ACC19}](https://github.com/user-attachments/assets/f5fa7e06-920c-47b4-8714-7fa324fd24e6)

Select Raspberry Pi OS (other)

![{68DDF76D-0C45-4FAA-9EB6-8AC719EC94F7}](https://github.com/user-attachments/assets/8a1fac04-5ddf-4d37-a4e3-3107b23c8a82)

Select Raspberry Pi OS Lite (64-bit) (bookworm)

![{BEE004C7-CEEF-46BD-8006-B95719D827EA}](https://github.com/user-attachments/assets/12a46341-9ba8-40ec-94e9-b5f8a8fb9daa)

Choose Edit Setting button

![{6BE520AC-C3BD-4B2D-BC46-72368C49A5C1}](https://github.com/user-attachments/assets/a6abeef8-f24d-45eb-b0da-1686b47f7f17)

On the General Tab

Edit settings for hostname, username and password, wireless LAN SSID and password, and your locale settings.

![{9D976FB4-6D67-4B45-A51B-61DD2707A3F6}](https://github.com/user-attachments/assets/212c167c-64db-4fe3-98a5-8794745ed440)

On the Service Tab

Check enable SSH
Choose one of the login auth methods

![{87D955B8-2C0C-42CC-BFB2-C40367644C60}](https://github.com/user-attachments/assets/960a9a83-4b7a-4369-b3b7-f19e9252e12f)

Press SAVE button.

Back on the 'Use OS customization?' dialog box, now press the YES button

You are now warned that the SD card you chose will be overwritten.  Make sure you chose the SD card and not your hard disk!

![{ABEB96BD-B38B-4ACD-BC9C-1EBCA64E2EDA}](https://github.com/user-attachments/assets/669922a3-6a63-46d1-9cec-f4a816632b59)

It then goes on with write and verify status display.

### On the Pi CPU - Getting initial access 

After your SD card is prepared, insert it into the Pi micro-SD card slot.  Note the gold contacts will face up toward the PC board.   Turn on power to the Pi.  It should boot up after many pages of long scrolling setup messages are done.  There will be several reboots as it configures itself the first time.  After it is done reboots are < 30 seconds. 

If you have a screen attached the IP address of the wired LAN will be displayed.  You should be able to use that address to log in via SSH if your LAN can see your house network.  If you do not have a screen you can also look in your router for the WiFi and wired address for this CPU.  

I initially used a USB keyboard and I logged in and ran the 'ifconfig' command to get the IP addresses for LAN (eth0) and WiFi (wlan0).   

    ifconfig 

![{2CD2EA4A-6AAA-4C02-9D69-8C332E087B14}](https://github.com/user-attachments/assets/33e253b2-b659-4acc-b24a-3cc0f430e99f)

![{547E930B-4EBF-4868-9A72-4408F029B59A}](https://github.com/user-attachments/assets/82eadf14-1053-4ff4-8ed3-94d5bec0f31a)

interface 'eth0' is the wired LAN and will only listen to the IC-905 control head to RF unit TCP-IP traffic.
interface 'wlan0' is the WiFi connection we want to connect to the Pi remotely with next.  Write down that IP address.

On a PC, open a terminal window and run ssh <wifi-ip-address-of-Pi3b>.  The first time you connect by ssh you will get a warning prompt and where you can accept the RSA security key offered.  Say YES and it will be stored in the .ssh/known_hosts file.

If you are on windows you may need to download and install ssh.  Once installed open a Cmd (aka terminal) window and run ssh.  An example:

  ssh k7mdl@192.168.2.xxx

That is a ssh with a username:IP_address.   The username is what you configured when you ran the imaging tool.  I used k7mdl.  Preconfigured images usually use the username 'pi'.   I set up a desktop short cut to run ssh with that command line.

### Installing the software

There is now an installation script included in the GitHub repository.   You can download a zip file from GitHub to the Pi or transfer the unzipped files to the CPU via scp file transfer from your PC.  The easiest way is to install git and then do a one-line clone command.  It will also be easier to pull down future updates this way.

I will use the GitHub clone approach here which assumes your Pi has internet access.

In the ssh session, run these commands to update the OS and set up our working environment and then kick off the install script.

    sudo apt install git
    git clone https://github.com/K7MDL2/IC905_Ethernet_Decoder.git
    cd IC905_Ethernet_Decoder
    chmod +x ./Decoder905_install.sh

An optional temp sensor (DHT11 is the first supported).  It is assigned to GPIO pin 15.  If you need to change it edit the install script before running it.  You can edit the /boot/firmware/config.txt manually or later too.

    ./Decoder905_install.sh

The install script will download OS update, all required Python module dependencies, edit the /boot/firmware/config.txt for temp sensor support, then copies a few files around to set up a systemd service to automatically start the program on bootup.  During operation if the program fails, systemd will automatically restart the program within 2 seconds.  If you use git or manually update the program files, you can rerun the install script to replace the service files and config and restart things.  You can rerun the script any time.   At the end of the script it will ask you to confirm to reboot.  Normally you say Yes, but you can say No to poke around and check things out first.   

You can run git pull command to sync your CPU with the GitHub files.  It will tell you what files have changed.  If you made customizations then back them up first.  I often rename the directory then start fresh with a new git clone. You can integrate your changes then.  A config file is in the works.   If only the main program TCP905.py is changed, then you can manually copy it to /usr/local/bin/ (set permissions to execute) and then reboot to use it, or manually restart the service.  It is best to see any release notes in case there are larger changes needed and how to accomplish them.

### If you have run the install script on builds before 17 Feb 2025
Initial scripts installed the program to run as a service under root user. With the 17 Feb 2025 updates it now runs under the accounts you installed with.  You should also use that account to make any changes.  The install script stores files in different locations than before.  You will need to do a manual one-time cleanup before you install wit the new script or you will likely have 2 copies of the program running.  The cleanup steps re documented here:

    https://github.com/K7MDL2/IC905_Ethernet_Decoder/issues/10#issuecomment-2664464030

### Add yourself to the gpio group

Use the command below to add yourself to the gpio permissions group.   $USER is the account yuo are running the program in.  The program is installed to run as a service under the user's account.

    sudo usermod -a -G gpio $USER 
    sudo reboot
    
On bootup check things out. 

Check your gpio permissions with  
   
    ls -l /dev/gpiomem

If not correct you cabn change them
    
    sudo chown root:gpio /dev/gpiomem
    sudo chmod g+rw /dev/gpiomem

Check the service started OK with these 

    systemctl --user status  Decoder905.service 
    journalctl --user -u Decoder905.service


### Operating the radio

When you reboot and log back in, the Decoder program should now be running as a service in the background and normal program screen output is redirected to a log file ~/Decoder905.log.  There is a small script file, view_log, that lets you watch the output in real time.  It is simply a 'tail -f ~/Decoder905.log' command.  I removed buffered print output in the Python program so the output is real time.

There is no need to view the output in normal use.  The program will run unattended in the background with low CPU usage.  The displayed output is a single text line created only by change events from the radio or time-stamped periodic temperature and humidity readings.  Things like turning the VFO, changing bands, filters, modes.  The rest of the time it sits idle looking for the next change message.   Temperature also is written to ~/Temperatures log with time stamps so you can monitor ambient and CPU temps 24/7.

The log file is appended so it will grow over time but slowly since it is an event log and temp data is periodic and can be configured for minutes or hours.

Assuming our program is running and we are connected to the radio's ethernet properly, run the script view_log (it is in the path) and then tune the VFO, change bands, and press PTT to see the events displayed.  Here is what my screen looks like:

![image](https://github.com/user-attachments/assets/4152bf6a-5b74-43a8-b9b3-495d514ccc7d)

Press Ctl-C one or more times to exit the viewing script.

Command history is saved so you can press the up cursor key to recall past commands.

### Optional Fan and sensor wiring

If you use a DHT11 or compatible sensor, the connections using standard pin header parts are not secure.  Same for a fan if you have one.  My heat sink and fan is a 2 wire on/off affair, not PWM.   I wanted it to switch on and off with temperature which the OS supports.  I used a piece of perf board and 2 JST connectors, fan and sensor with a transistor, resistor, and diode.  It plugs directly onto the IO header.   I soldered JST plug side pins directly on the sensor pins so it plugs straight into the socket.  The diode goes across the fan socket pins (cathode to 5V) and the resistor goes between the base of the PN2222A and GPIO pin 14.  The sensor is using GPIO 15.  The relay board using other nearby GPIO pins.

![20250218_145955](https://github.com/user-attachments/assets/c5c6e636-d2c7-46fb-a767-111461200708)

![20250218_150015](https://github.com/user-attachments/assets/b32e8f2d-be1f-43f8-ad8e-2542f31cf84a)

If the sensor is influenced too much by the CPU heat then I can easily use a extension cable and use VHB tape to stick it somewhere else.

To set up the OS to control temperature with a 5C hysteresis, add this line to the /boot/firmware/config.txt file

    dtoverlay=gpio-fan,gpiopin=14,temp=56000

The 56000 is 56000 milliCelsius or 56C.  Turns on at 56, off at 51.  Set it to your preference.

### SD card file system check (optional)

On my Pi3B with SD card I set it to do a file system check each boot.   There are other step that can be taken to reduce SD card writes and prolong SD card life such as send log file to a RAM disk, optionally periodically write them to the SD card and limit file sizes.  There is a way to setup a read-only file system.  For a dedicated band decoder our needs are small so I plan to check these larger options out later.  For now the fsck.

Get the device you are running on with this command and note the device returned.  /dev/mmcblk0p2 in my case.

    k7mdl@Decoder905A:~ $ mount | grep "on / "
    /dev/mmcblk0p2 on / type ext4 (rw,noatime)

Then set it to be checked on boot

    k7mdl@Decoder905A:~ $ sudo tune2fs -c 1 /dev/mmcblk0p2
    tune2fs 1.47.0 (5-Feb-2023)
    Setting maximal mount count to 1

Check it is setup by looking for a positive value in the last column for the root (/) partition.  '1' in this case.

    k7mdl@Decoder905A:~ $ cat /etc/fstab
    proc            /proc           proc    defaults          0       0
    PARTUUID=3ca14958-01  /boot/firmware  vfat    defaults          0       2
    PARTUUID=3ca14958-02  /               ext4    defaults,noatime  0       1
    # a swapfile is not a swap partition, no line here
    #   use  dphys-swapfile swap[on|off]  for that

Doing this may cause the boot time to be longer but you are likely to catch SD card errors sooner and hopefully repair them vs losing the whole card.   Looking at my journal log file the fsck process was less than 1 second. The Lite OS version does not have that many total files.

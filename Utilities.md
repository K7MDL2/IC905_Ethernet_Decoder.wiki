The program processes TCP messages from the output of a tcpdump utility program.  rules are supplied to tcpdump at startup to filter out everything except TCP messages to port 50004 in a range of packet sizes.  This efficiently reduces the traffic our application has to process allowing for low CPU usage.

There are other utilities of interest and a few scripts I wrote to install our application, view or check status and make some common operations easier.

* tcpdump - already mentioned but you can run it manually.  For example, I use it standalone to watch for ARP messages at startup and shutdown to help see hat is going on when the 905 has disconnect problems.

* chk_dht11 - A script that looks at the file system where the output of the dht11 sensor is recorded.  The Pi natively supports the dht11 (in Pi OS bookworm+).  Located in /usr/local/bin.

* view_log - a script to view the program output real time.  It is just a linux 'tail' command.  The program text output (aka stdout) is redirected to a file in the home directory called Decoder905.log.  It starts with next new line.  If you want to see past events, then open the file in an editor or use cat or tail.  Located in /usr/local/bin.

* start_TCP905 - manually starts the systemd service called Decoder905.service. Note the service starts the program TCP905.py located in /usr/local/bin and also does the stdout and stderr redirection.  Located in /usr/local/bin.

* stop_TCP905 - manually stops the systemd service called Decoder905.service.  Located in /usr/local/bin.

* Decoder905_install.sh - This is the installation and upgrade script.  It will update the OS and install/update the required libraries and copy files to their destinations, changing permissions on them if needed.  You can run this at any time.  One caution though - if you customize the ~/Decoder905.config file (as many will), it will be overwritten by the script.  There are many ways to handle this.  Can make a backup file, make it read-only, or edit the original file in ~/IC905_Ethernet_Decoder folder before running this script.   Remember, if this file was updated from GitHub, you need to make it executable again (chmod +x filename) to allow it to execute.   This script will also check the Pi Model number and if a Pi 5, will copy down a different gpio library.

* git - if you change directory to ~/IC905_Ethernet_Decoder, you can use the git pull command to bring down the latest GitHub project repository changes.  This will overwrite the older files.   If you changed one of them then there will be a conflict.  How you handle that depends on what and why you changed the file(s).  If you are not too worried about those local changes, you can use git stash followed by git pull.  The 'stash' will have the changes set aside.  See Git docs for more.

There is no utility like view_log for the ~/Temperature.log file.  Just use cat, tail and an editor.


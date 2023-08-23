Unless things have changed recently, Raspbian OS doesn't have the git program pre-installed. Not a big deal, you can install it with a simple command.

`sudo apt install -y git`

You can test it by simply running `git` with no command line parameters. If it works, you can simply run the following command to clone the code to a temporary local copy on your Raspberry Pi.

`git clone https://github.com/larry-athey/rpi-smart-still`

You will end up with a directory named `rpi-smart-still` in the current directory. Then execute the following commands to install the system.

`cd rpi-smart-still/Undercarriage/`

`./install.sh`

Follow all of the prompts that you are presented with. The very end of the installation script will instruct you to make a couple changes in `raspi-config` and to copy & paste the cron job on your screen into the cron editor.

Reboot your Raspberry Pi and you're off to the races. You can then pull up the web UI from another computer, tablet, or cell phone on the same WiFi network with `http://ip-address-of-your-pi`

You can then safely delete the `rpi-smart-still` directory since it won't be needed again on the Raspberry Pi itself.
Unless things have changed recently, Raspbian OS doesn't have the git program pre-installed. Not a big deal, you can install it with a simple command.

`sudo apt install -y git`

You can test it by simply running `git` with no command line parameters. If it works, you can simply run the following command to clone the code to a temporary local copy on your Raspberry Pi.

`git clone https://github.com/larry-athey/rpi-smart-still`

You will end up with a directory named `rpi-smart-still` in the current directory. Then execute the following commands to install the system.

`cd rpi-smart-still/Undercarriage/`<br>
`./install.sh`
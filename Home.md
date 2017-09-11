Welcome to the Pi-Secure wiki!

# What you can do with Pi_Secure:
Do you are scared that other people enter your living area without
you know that? Or you are scared that somebody brake in you house?

## You can be helped out!
With this software you can easy setup a camera and connect it with a Raspberry Pi.
You add faces in the databank and if somebody that is not listed in the databank you will be notified per mail and
with a push message at you phone. (The mail stuff is still work in progress).

### What you will need:
1. A computer
2. A Raspberry Pi (recommended version 3)
3. A camera with cable
4. An instapush account
5. A smartphone 
6. Internet :)
7. Python 3

# Let`s start:
1. First we need to go to [instapush.im](https://instapush.im/auth/register) and create an account. Just type some fake data inside ;) (but a real mail adress)
2. Then go to Apps and then to `Add Application`. From their you have to enter a name for that type in`Py-Secure`. Then go to `Add Event` and type in `Warning` as title, `time` for trackers and at last `An unknown person enters you area at {time}` and go to `Add Event`. Now we are done here but don`t close the side.
3. Copy the whole folder "Pi-Secure-master" except the ui.py script to your Raspberry.
4. Go to [Python.org](https://www.python.org/downloads/) and search for Python 3 and you operating system or you go to [Anaconda.com](https://www.anaconda.com/download/) and install this (I recommend the second way).
5. Read in my install Guide for Windows how to install Openv for Windows. If you are running Debian Ubuntu you can use my Script opencv_setup.sh.
6. After you install it for you Operating System we move to the Raspberry Pi 3. Open the folder that you copied to your Desktop and start the `opencv_setup.sh` script. This will take some time.
7. After the installation you will run `Server.py` script. This will create a folder at your Desktop called `Pi_Secure` after that minimize the window and run `setup.py` and follow the instruction of the script (there is only one ^^). After that you can delete the `Pi_Secure-master` folder but make sure you don`t miss something.
8. Now you have to type `ifconfig` in a terminal (Black window) and copy your Ip adress. After that open the `server.py` script and search for host
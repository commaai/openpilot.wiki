# Hardware/software requirements
openpilot cannot run on every device and operating system. If you want to tweak openpilot code or help with by contributing pull requests you will need to have a device you can run it on. The latest version of openpilot can run on a comma two device, or on a computer running Ubuntu 20.04 (older versions will probably work, but all of development is currently done on 20.04 so it should probably be used), or MacOS (10.15 is the one we use for testing, other may or may not work) 

If you want to run the actual model on the computer you will also need a GPU with openCL support. Nvidia is used for development and is known to work. 

If you have a comma two, you can connect to it from a computer running Windows. 

# Setup
comma two already includes everything you need for development. For Ubuntu you'll need to clone openpilot and install some libraries. We wrote some scripts to make this easier. 
* First clone openpilot to your home directory(~)
* Go into ~/openpilot/tools and run ./ubuntu_setup.sh . If it complains about pyenv follow the steps on the console.
* Go up into ~/openpilot and run ./update_requirements.sh
* If this was all successfull you should now have all of the needed libraries for development. The next 2 steps will check if everything works
* Build in ~/openpilot by running `scons -j$(nproc)`
* The build should pass without issues. Go to ~/openpilot/selfdrive/ui and run ./ui . You should now see openpilot UI running on your computer.
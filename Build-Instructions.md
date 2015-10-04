## Robot Setup
Initial robot setup instructions can be found [here] (Robot Setup).

## Setting up your OS

The OS that currently works without any problems or further changes is **Ubuntu 14.04 LTS 64-bit** (the long-term release one). Use anything else at your own risk!

You can run the OS natively on its own partition, or in a VM, although initial setup of networking on the VM will be a bit fiddly. On Windows, good VM's are VMWare Workstation (which CSE students get for free) and VirtualBox.

NOTE: If you need to Flash the robot (i.e. its a new one) its recommended to start the [[Flashing]] process before you start the build process as it can take some time.

## Setting up a github account
 * Create yourself a github account: https://github.com/signup/free
 * Install your ssh public key into your github account at https://github.com/account/ssh.

    Note: If you don't have one you can make one by running: "ssh-keygen -t rsa" (without ") The key will be placed in ~/.ssh/id_rsa.pub
 * Set up your git settings to correspond to your github account

    git config --global user.name "Firstname Lastname"

    git config --global user.email "your_email@youremail.com"

## Setting up the build environment

Before you begin you need to have a few dependencies installed namely: cmake and developer versions of zlib & glib. Try:

    # Should have CMake 2.8.12.2, earlier versions tend to have other issues
    sudo apt-get install cmake zlib1g-dev libglib2.0-dev

    # Extra libraries for 64 bit. Might be able to skip these on a 32-bit machine
    sudo apt-get install libc6-i386 lib32z1-dev libstdc++6:i386 libbz2-1.0:i386 libfreetype6:i386 libglib2.0-0:i386 libsm6:i386 libxrandr2:i386 libfontconfig1:i386

Get our repository and run the build script by copy and pasting the following:

    git clone git@github.com:UNSWComputing/rUNSWift.git runswift
    cd runswift
    bin/build_setup.sh

This will:
 * Set up your .bashrc with some robocup environment variables.
 * Add your ssh key to the image on the robots.
 * Download the cross toolchain (CTC) and generate some Makefiles.
 * Do an initial release and debug build.

This can take a long time, maybe half an hour, so now is a good time to go do something else.


## Setting up an Eclipse IDE Project
You can edit the code from Eclipse CDT. The benefit is it is easier to navigate around the code and you get pre-compiled error warnings as you write the code. The steps are:
 * Download and install Eclipse CDT (http://www.eclipse.org/downloads/ choose the Eclipse for C/C++ Developers).
 * Run eclipse CDT.
 * Choose File - Import - C/C++ Existing Code as Makefile Project - Select Linux GCC as Toolchain - Choose the runswift code project path
 * Done!

## Setting up your networking

You are going to need two things:
 1. Access to the internet (choices are uniwide or CSE quota)
 1. Access to the rUNSWift network (you can do this both wirelessly and wired in the lab, the router is the one sitting on the shelf between where Richard and Jack sit)

Typically, what people do is have rUNSWift on a wired connection and have uniwide on their wireless connection. If you do this, you will need to do some configuration so that your computer doesn't try to access internet through your wired rUNSWift connection. You will also need to do some extra stuff if you're running on a VM. You can figure out how to do both of these things in [[Troubleshooting]], or feel free to ask one of the team members.

## Syncing with the robot

Make sure the robot you are syncing with has been set up - check [[Robots]]. If you are syncing with Tank:

    nao_sync <args> tank

or

    nao_sync <args> -b build-relwithdebinfo tank

The first is for normal execution, the second is if you want debugging symbols (it will sync from the build-relwithdebinfo directory instead, so make sure you run 'make' there instead of in your build-release directory). You should learn more about the other nao_sync flags with `nao_sync --help`. Typically, you will run `nao_sync -r tank` to sync runswift.

## Running the code

You can either:
* ssh into the robot with `ssh nao@tank.local` and run the 'runswift' command, or
* Load runswift by triple tapping the robot's chest

Either way, after doing this you will need to double tap the chest to make it stiffen its body, and then toggle to penalized/playing modes with single taps of the chest.

There is more information on the button press interface and indicator lights at [[Button Presses For Nao]].

## Summary

So basically, from now on your build process will be something like:
 1. \<Make changes to code\>
 1. cd build-release; make;
 1. nao_sync -r tank
 1. Launch the robot through button presses
 1. (Depending on what you're doing) Connect to the robot via [[Offnao]] and track its progress

## Other Options

Flags for cmake:
- -DUSING_SMALL_FIELD=1 will revert the code to work on the 2012 (small) field
- -DUSING_SMALL_FIELD=0 will make the code work with the 2013 (large) field

Omitting the flag will use whatever the previous value was, which will be for the 2013 field if you haven't set it to the small field previously.

## Changing to Debug Build (or changing build type generally)

If you want a build type other than the defaults (like a full debug build), you can change the build type using the below command. Changing "Debug" to "Release" will create a release build, etc.  Note that if you have used the 2014 version of build_setup.sh, you already have a RelWithDebInfo build directory (will have some debug info, but line numbers may not match up exactly).

cmake .. -DCMAKE_TOOLCHAIN_FILE="$RUNSWIFT_CHECKOUT_DIR"/toolchain-1.14.cmake -DCMAKE_BUILD_TYPE=Debug
make

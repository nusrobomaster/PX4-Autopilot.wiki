# INCOMPLETE DON'T USE YET

Welcome to the PX4-Autopilot wiki!

For our development, the Ubuntu is the best environment to develop. It is highly encouraged that all members use Ubuntu as the following instructions were tested successfully on Ubuntu.

This setup is a long process so be patient and follow each command diligently. 

# Procedure to setup Nuttx for developing
1. Gperf installation

   `sudo apt-get install -y gperf`

2. Install qt5 and qt5  default
  
   `sudo apt-get install qt5-default`

3. From Nuttx apache homepage, follow the installation commands for Ubuntu:

   `sudo apt install \
bison flex gettext texinfo libncurses5-dev libncursesw5-dev \
gperf automake libtool pkg-config build-essential gperf genromfs \
libgmp-dev libmpc-dev libmpfr-dev libisl-dev binutils-dev libelf-dev \
libexpat-dev gcc-multilib g++-multilib picocom u-boot-tools util-linux`

    `sudo apt install kconfig-frontends` -  gives you the interactive frontend for configuration.

    `sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi` -  the toolchain to aid our development for ARM architecture.

    Now make directory called _nuttx_ anywhere you feel it should be. 

    `cd`
    `mkdir nuttx`
    Move into that directory
    `cd nuttx`
    Now we are going to close two repositories into the current folder:

    `git clone https://github.com/apache/incubator-nuttx.git nuttx`

    `git clone https://github.com/apache/incubator-nuttx-apps apps`

    `git clone https://bitbucket.org/nuttx/tools.git tools`

    You should be able to see three folders inside nuttx : nuttx, apps and tools
    Prepare the kconfig-frontends. Run the following commands in sequence:
 
    `cd tools/kconfig-frontends`

    `./configure --enable-mconf --disable-nconf --disable-gconf --enable-qconf --prefix=/usr
make`

    `sudo make install`

    `sudo ldconfig`

    `cd ../..` -- you should now be in the nuttx folder.

    We now have all the essentials for building the `.bin` file. This file will flash the operating system onto the board.

    Move into the nuttx repository. (Yes there are two folders named nuttx).

    `cd nuttx`

    We are working on the stm32f4discovery board. So we will configure the command shell for that board.

    `./tools/configure.sh -l stm32f4discovery:nsh`

    Now make the _bin_ file.

    `make`
   
     The build will complete by generating the binary outputs inside nuttx directory. Typically this includes the nuttx ELF file (suitable for debugging using gdb) and a nuttx.bin file that can be flashed to the board.

    To clean the build:

    `make clean`

4. To flash the bin file, and future bin files, we'll be using a tool called _openocd_. To install it:
     
    `sudo apt install openocd`
    
    Move out out the folders and repository before moving on to the next command.
    `cd ../..`. -- this will move you out of both the _nuttx_ folders. The command `ls` should only show one _nuttx_ folder

5. Git clone official px4 github
   Preparing px4 environment from px4 website. This will take some time, so document every process along the way. 
   
   Downloading the PX4 source code:

   `git clone https://github.com/PX4/PX4-Autopilot.git --recursive`

    Move into the folder:
  
    `cd PX4-Autopilot`

    Then run the following command. It will perform the installation for you.

    `bash ./Tools/setup/ubuntu.sh`

    Now you'll have to restart your computer.

   ###  Cross-Compiler

    We will now make a cross-compiler. This means that we are making code for a platform different from the one you're currently developing. We'll be using the GCC compiler. Follow the commands below for installation:

    `sudo apt-get install -y gcc-8-arm-linux-gnueabihf g++-8-arm-linux-gnueabihf`

    `sudo apt-get install -y gcc-8-aarch64-linux-gnu g++-8-aarch64-linux-gnu`

    `sudo update-alternatives --install /usr/bin/aarch64-linux-gnu-gcc aarch64-linux-gnu-gcc /usr/bin/aarch64-linux-gnu-gcc-8 100 --slave /usr/bin/aarch64-linux-gnu-g++ aarch64-linux-gnu-g++ /usr/bin/aarch64-linux-gnu-g++-8`

    `sudo update-alternatives --config aarch64-linux-gnu-gcc`

    If the last command returns saying that no configuration is possible or something, it's fine.


    ### Clang installation:

    `sudo apt-get install clang`


    ### ROS/Gazebo Installation.

    This will install the Robot Operating System and Gazebo simulation.

    To install the development toolchain:

    1. Download the script in a bash shell: 

    `wget https://raw.githubusercontent.com/PX4/Devguide/master/build_scripts/ubuntu_sim_ros_melodic.sh`
    2. Run the script:
 
    `bash ubuntu_sim_ros_melodic.sh`

    You may need to acknowledge some prompts as the script progresses. Press _Enter_.
    
7. ### FAST RTPS installation

    Now is the tricky part. If this step goes wrong the debugging of errors is very tedious.

    You might already have the following packages but do install just to make sure.

    `sudo apt install cmake g++ python3-pip wget git` 

    `sudo apt install libasio-dev libtinyxml2-dev`

    `sudo apt install libssl-dev`

    `pip3 install -U colcon-common-extensions vcstool`    

     Create a Fast-DDS directory and download the repos file that will be used to install eProsima Fast DDS and
its dependencies:

     `mkdir ~/Fast-DDS` ---- Don't worry about the file location, the '~' character takes care of it

     `cd ~/Fast-DDS`

     `wget https://raw.githubusercontent.com/eProsima/Fast-DDS/master/fastrtps.repos`

     `mkdir src`

     `vcs import src < fastrtps.repos`

     `colcon build`

     `echo 'source ~/Fast-DDS/install/setup.bash' >> ~/.bashrc` ---- this will run a colcon instance every time the terminal is open.

     ### Fast DDS-Gen installation

     This requires Java version 11 and gradle.

     Installing Java:
   
     `sudo apt install default-jdk`

     Configuring it to version 11:

     `update-alternatives --config java`

     This will bring up an interactive shell. Press the number that corresponds to version 11 and press _Enter_.

     #Gradle Installation

     Follow the following commands:
  
     `VERSION=6.5.1`

     `wget https://services.gradle.org/distributions/gradle-${VERSION}-bin.zip -P /tmp`

     `sudo unzip -d /opt/gradle /tmp/gradle-${VERSION}-bin.zip`

     `sudo ln -s /opt/gradle/gradle-${VERSION} /opt/gradle/latest`

     We will setup the environment variable. We will use a traditional text editor **vim**. You can use any text editor that you're familiar with too, just take note of the file locations.

     `sudo apt install vim`

     `sudo vim /etc/profile.d/gradle.sh` ----- This will take you inside the vim editor interface.

      This editor is very old and can only be operated by keyboard commands.

      Press the key _i_ on your keyboard to enter edit mode.

      Now paste the following configuration:
    
      `export GRADLE_HOME=/opt/gradle/latest`
      `export PATH=${GRADLE_HOME}/bin:${PATH}`

      Press the _Esc_ key to exit edit mode.

      Now type `:wq` and hit `Enter`. This will write and quit the file, meaning that it's saved.

      We give the script execute rights, so that it can be run. 

      `sudo chmod +x /etc/profile.d/gradle.sh`. ---- chmod modifies the permission of files and folders.

      Lastly source the file:
     
      `source /etc/profile.d/gradle.sh`

      To verify:
  
      `gradle -v`.  ---- it should return the version your using.

      Remember that we are still in the Fast DDS-Gen installation.
 
      Compile Fast DDS-Gen by following the steps below:

      `cd ~`

      `git clone --recursive https://github.com/eProsima/Fast-DDS-Gen.git`

      `cd Fast-DDS-Gen`

      `gradle assemble`

      `./gradlew assemble`

      
      


Install fast-cdr and fast-ddd (best perform source installation) (https://buildmedia.readthedocs.org/media/pdf/eprosima-fast-rtps/latest/eprosima-fast-rtps.pdf)
(https://github.com/eProsima/Fast-DDS)
While installing gradle use version openjdk v11cd Install gradle version 6.7.1
Git clone px4-autopilot from robomasters GitHub (dev Huimin dev a v2 branch) 
Make the bin file
(if your python is not detected, it’s most likely that it is not linked. So use the following command)
sudo ln -s /usr/bin/python3 /usr/bin/python
Upload the boot loader of NuttX first before (nus robomaster px4 bootloader) checkout Huimin branch
dfu-util -a 0 --dfuse-address 0x08000000 -D nuttx.bin. (no need this thing anymore)
Before bootloading and uploading, one should short the circuit to put it in flash mode
Make robomaster_dev-a upload from the robomaster autopilot repo 
minicom -D /dev/ttyACM0
Ctrl+A, Z, U to format


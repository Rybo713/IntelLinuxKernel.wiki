### Installation

1. Select a branch

2. Clone the repo using the clone button

3. Go into the directory

`cd ~/IntelLinuxKernel`

4. Rename config file to .config

`mv ~/IntelLinuxKernel/config ~/IntelLinuxKernel/.config`

5. Compile the kernel

`sudo make -j$(nproc --all)` Note: `(nproc -all)` uses all your cpu cores to compile the kernel

6. Compile the rest of the kernel

`sudo make modules_install`

7. Install the kernel into your system

`sudo make install`

8. Reboot your system and select version with -ILK at the end

9. That's it!

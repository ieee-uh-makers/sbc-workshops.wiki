## Getting Started
* Have access to a Linux system, either with a keyboard/mouse via [[Remote Access]] with SSH
* Open a terminal

### `man` (Open the manual for a command)
One of the most important commands in Linux that documents how a command works and what arguments / flags it accepts. Use the arrows to scroll. When you are done reading the manual, press `SHIFT+Q` or `:q`

Example: `man pwd`

## Navigation
One of the most important basic tasks command line is used for is navigating the file system.

### `pwd` (Print Working Directory)
Prints the directory you are currently located in. If you just opened a new terminal or logged in via SSH, this will be your home directory, located at `/home/username`.

Example:
```
phorous@tensor ~> pwd
/home/phorous
```

### `ls` (List Directory)
Lists files and directories (aka folders) in the current directory. Before we can do anything in our current directory, its useful to know what files or directories we can interact with. Files that end with a / are directories. A common practice is to use the flags `-lh` after the command to display useful information about the files.

Example (Listing the current directory):
```
phorous@tensor ~> ls -lh
4.0K drwxrwxr-x 23 phorous phorous 4.0K Dec  5 11:38 anaconda3/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Desktop/
4.0K drwxrwxr-x  2 phorous phorous 4.0K Feb 20 21:13 Docker/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Documents/
4.0K drwxr-xr-x  3 phorous phorous 4.0K Mar 20 19:24 Downloads/
4.0K drwxrwxr-x  4 phorous phorous 4.0K Apr  7 22:04 Git/
 20K drwxrwxr-x  6 phorous phorous  20K Apr 28 14:45 keras-mobile-detectnet/
145M -rw-r--r--  1 phorous phorous 145M Apr  7 13:57 libcudnn7_7.5.0.56-1+cuda10.0_amd64.deb
134M -rw-r--r--  1 phorous phorous 134M Apr  7 13:57 libcudnn7-dev_7.5.0.56-1+cuda10.0_amd64.deb
4.0K drwxrwxr-x  4 phorous phorous 4.0K Jan  1 19:20 Mount/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Music/
4.0K drwxrwxr-x  3 phorous phorous 4.0K Mar 20 19:24 nvidia/
797M -rw-r--r--  1 phorous phorous 797M Apr  7 14:04 nv-tensorrt-repo-ubuntu1804-cuda10.0-trt5.0.2.6-ga-20181009_1-1_amd64.deb
4.0K drwxr-xr-x  4 phorous phorous 4.0K Mar 20 19:20 Old/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Pictures/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Public/
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Templates/
 24K -rw-rw-r--  1 phorous phorous  22K Apr  7 23:26 Untitled.ipynb
4.0K drwxr-xr-x  2 phorous phorous 4.0K Nov 13  2018 Videos/
4.0K drwxrwxr-x  4 phorous phorous 4.0K Mar 16 09:00 workspace/
```

Example (Listing a different directory):
```
phorous@tensor ~> ls -lh Git
total 8.0K
drwxrwxr-x 7 phorous phorous 4.0K Dec  9 10:43 docker-neo4j/
drwxrwxr-x 4 phorous phorous 4.0K Apr  7 22:05 KerasToTensorRT/
```

### `cd` (Change Directory)
Change directory or folder. Say we want to open our "Git" directory to interact with the files there:
```
phorous@tensor ~> cd Git/
phorous@tensor ~/Git> 
```

Example (Change to previous directory):
```
phorous@tensor ~/Git> cd ..
phorous@tensor ~> 
```

Example (Change to home directory):
```
phorous@tensor ~/Git> cd
phorous@tensor ~> 
```

## File / Directory Manipulation
### `mkdir` (Make Directory)
Create a new directory (folder).

Example:
```
phorous@tensor ~/Git> mkdir new_project
phorous@tensor ~/Git> ls
docker-neo4j/  KerasToTensorRT/  new_project/
phorous@tensor ~/Git> cd new_project
phorous@tensor ~/G/new_project> 
```

### `touch` (Create a new file)
Example:
```
phorous@tensor ~/G/new_project> touch myfile
phorous@tensor ~/G/new_project> ls
myfile
```

### `nano` (Text Editor)
Opens a file in `nano`, an easy to use text editor. When you are done editing a file, press `CTRL+X` and then either `y` or `n` depending on whether you wish to save or not.

Example: `nano myfile`

### `cp` (Copy file or directory)
Example (Copy a file):
```
phorous@tensor ~/G/new_project> cp myfile myfile_copy
phorous@tensor ~/G/new_project> ls
myfile  myfile_copy
```

Example (Copy a directory aka recursive copy):
```
phorous@tensor ~/G/new_project> cd ..
phorous@tensor ~/Git> cp -r new_project/ new_project_copy
phorous@tensor ~/Git> ls
```

### `mv` (Move file or directory)
Note: `mv` does not require a `-r` flag when working with directories.

Example:
```
phorous@tensor ~/Git> mv new_project_copy/ new_project_copy_renamed
phorous@tensor ~/Git> ls
docker-neo4j/  KerasToTensorRT/  new_project/  new_project_copy_renamed/
```

### `rm` (Remove file or directory)
Example (Remove File):
```
phorous@tensor ~/Git> cd new_project
phorous@tensor ~/G/new_project> rm myfile
phorous@tensor ~/G/new_project> ls
myfile_copy
```

Example (Remove directory aka recursive removal):
```
phorous@tensor ~/G/new_project> cd ..
phorous@tensor ~/Git> rm -r new_project/
phorous@tensor ~/Git> ls
docker-neo4j/  KerasToTensorRT/  new_project_copy_renamed/
```

### `cat` (Prints a file to the screen)
Example:
```
phorous@tensor ~> cat /proc/cpuinfo 
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 58
model name	: Intel(R) Core(TM) i7-3770K CPU @ 3.50GHz
stepping	: 9
microcode	: 0x20
cpu MHz		: 1604.766
cache size	: 8192 KB
physical id	: 0
siblings	: 8
core id		: 0
cpu cores	: 4
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 cx16 xtpr pdcm pcid sse4_1 sse4_2 popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm cpuid_fault epb pti ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid fsgsbase smep erms xsaveopt dtherm ida arat pln pts flush_l1d
bugs		: cpu_meltdown spectre_v1 spectre_v2 spec_store_bypass l1tf
...
```

There are many more useful things you can check this way, such as the current system memory info at `/proc/meminfo`.


## System Commands
### `sudo` (Execute a command with administrative permissions)
Example: `sudo reboot`

### `exit` (Ends the current session)
This will close your terminal or log you out of ssh.

Example:
```
phorous@tensor ~/Git> exit
Connection to __.__.__.__ closed.
carroll@Carrolls-MacBook-Pro ~> 
```

### `reboot` (Reboots the computer)
Note: you must run this command with root (aka administrative) permissions in order for this to work. Usually that means doing a `sudo reboot`, or doing `su` followed by a `reboot`.

### `dmesg` (Prints useful information for debugging drivers / hardware issues)

### `mount` (Shows all mounted filesystems)
This command will show all mounted hard drives / solid state disks / sd cards, usb drives and the corresponding device and mount point in the filesystem

Heres example output from a Mac (MacOS is related to Linux and shares many of the same commands):

```
carroll@Carrolls-MacBook-Pro ~> mount
/dev/disk1s1 on / (apfs, local, journaled)
devfs on /dev (devfs, local, nobrowse)
/dev/disk1s4 on /private/var/vm (apfs, local, noexec, journaled, noatime, nobrowse)
map -hosts on /net (autofs, nosuid, automounted, nobrowse)
map auto_home on /home (autofs, automounted, nobrowse)
```

### `df` (Display free disk space)

```
carroll@Carrolls-MacBook-Pro ~> df -h
Filesystem      Size   Used  Avail Capacity iused               ifree %iused  Mounted on
/dev/disk1s1   932Gi  557Gi  373Gi    60% 2923545 9223372036851852262    0%   /
devfs          189Ki  189Ki    0Bi   100%     652                   0  100%   /dev
/dev/disk1s4   932Gi  1.0Gi  373Gi     1%       1 9223372036854775806    0%   /private/var/vm
map -hosts       0Bi    0Bi    0Bi   100%       0                   0  100%   /net
map auto_home    0Bi    0Bi    0Bi   100%       0                   0  100%   /home
```
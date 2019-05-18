## Getting Started
* Have access to a Linux system, either with a keyboard/mouse via [[Remote Access]] with SSH
* Open a terminal

## Navigation
One of the most important basic tasks command line is used for is navigating the file system.

### pwd (Print Working Directory)
Prints the directory you are currently located in. If you just opened a new terminal or logged in via SSH, this will be your home directory, located at `/home/username`.

Example:
```
phorous@tensor ~> pwd
/home/phorous
```

### ls (List Directory)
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

### cd (Change Directory)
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

### mkdir (Make Directory)
Create a new directory (folder).

Example:
```
phorous@tensor ~/Git> mkdir new_project
phorous@tensor ~/Git> ls
docker-neo4j/  KerasToTensorRT/  new_project/
phorous@tensor ~/Git> cd new_project
phorous@tensor ~/G/new_project> 
```

### touch (Create a new file)
Example:
```
phorous@tensor ~/G/new_project> touch myfile
phorous@tensor ~/G/new_project> ls
myfile
```

### cp (Copy file or directory)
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

### mv (Move file or directory)
Note: `mv` does not require a `-r` flag when working with directories.

Example:
```
phorous@tensor ~/Git> mv new_project_copy/ new_project_copy_renamed
phorous@tensor ~/Git> ls
docker-neo4j/  KerasToTensorRT/  new_project/  new_project_copy_renamed/
```

### rm (Remove file or directory)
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

### exit (Ends the current session)
This will close your terminal or log you out of ssh.

Example:
```
phorous@tensor ~/Git> exit
Connection to __.__.__.__ closed.
carroll@Carrolls-MacBook-Pro ~> 
```

### reboot (Reboots the computer)
Note: you must run this command with root (aka administrative) permissions in order for this to work. Usually that means doing a `sudo reboot`, or doing `su` followed by a `reboot`.
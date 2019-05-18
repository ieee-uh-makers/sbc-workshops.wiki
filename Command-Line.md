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
Lists files and directories (aka folders) in the current directory. Before we can do anything in our current directory, its useful to know what files or directories we can interact with. Files that end with a / are directories.

Example:
```
phorous@tensor ~> ls
anaconda3/
Desktop/
Docker/
Documents/
Downloads/
Git/
keras-mobile-detectnet/
libcudnn7_7.5.0.56-1+cuda10.0_amd64.deb
libcudnn7-dev_7.5.0.56-1+cuda10.0_amd64.deb
Mount/
Music/
nvidia/
nv-tensorrt-repo-ubuntu1804-cuda10.0-trt5.0.2.6-ga-20181009_1-1_amd64.deb
Old/
Pictures/
Public/
Templates/
Untitled.ipynb
Videos/
workspace/
```

### cd (Change Directory)
Change directory or folder. Say we want to open our "Music" folder:
```
phorous@tensor ~> cd Music/
phorous@tensor ~/Music> 
```

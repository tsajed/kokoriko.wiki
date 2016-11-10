# Idea  : Use user git and user git-lfs in order to push and pull large files easily to any git repository

## Use existing git to clone from git source
`module load application/git/1.7.10.1`

## Download git from source code
`git clone git://git.kernel.org/pub/scm/git/git.git`

## Configure and install git on your user
`cd git`

`make configure`

`./configure --prefix=/home/user`

`make all doc`

`make`

`make install`

## Add git directory path to your .bashrc
`vim ~/.bashrc`

`export PATH="/home/user/git:$PATH"`

`source ~/.bashrc`

## Download git-lfs from source code
`wget https://github.com/github/git-lfs/releases/download/v1.4.4/git-lfs-linux-amd64-1.4.4.tar.gz`

`tar -xvf git-lfs-linux-amd64-1.4.4.tar.gz`

## Go to git-lfs folder and install
`./install.sh`

### If permission problem, go to install.sh file and edit the $prefix initialization to /home/user

## Add git-lfs directory to your path by editing the .bashrc file
`export PATH="/home/user/git-lfs-1.4.4:$PATH`

### Make sure you load your bashrc using source everytime you log in.  Now you can clone vadims secret code and see if its downloading all data. Make sure you use 'screen' or a different software before you git clone so that you can exit the screen and the job will run in background

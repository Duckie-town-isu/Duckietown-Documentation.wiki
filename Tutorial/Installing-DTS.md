There are two prerequisites to installing Duckietown Shell (DTS)

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/)
2. [Docker](https://docs.docker.com/desktop/install/ubuntu/)

## Install Basic Dependencies

```
$ sudo apt update
$ sudo apt install -y python3-pip git git-lfs curl wget
```

## Configure the Docker Group

Docker usually requires sudo to run commands and build images. This will cause DTS shell will run into permission issues. Adding your user to the Docker group will let you run all of the Docker commands without sudo.

```
$ sudo adduser `whoami` docker
```

After running the command re-login into your account to put the group change into effect.

## Install Docker Compose

```
$ sudo apt-get install docker-compose
```

## Install DTS

```
$ pip3 install --no-cache-dir --user -U duckietown-shell
$ dts --set-version daffy
```

## Update your token

1. Login to [duckietown.org](https://www.duckietown.org/pm_login) and login using
Username: autonomous_robot
Pwd: ARC Flash
2. Navigate to [Your token](https://www.duckietown.org/site/your-token) and tripple click to copy the entire token. 
3. Navigate to a terminal and paste your token in place of <YOUR TOKEN>
```
$ dts tok set <YOUR TOKEN>
```

## Testing your DTS Installation

Then test your DTS installation by running

```
$ which dts                     # Output: /home/<username>/.local/bin/dts
$ dts challenges --info         # Output: You are successfully authenticated: 
                                #              ID, name, etc.                               
```
If `which dts` does not return the desired output, you need to add that to $PATH variable in your ~/.bashrc using a text editor like vim
1.
``` 
$ vim ~/.bashrc 
```
2. Scroll to the bottom of the file using arrow keys
3. Press i to enter insert mode and copy the next line (Ctrl + Shift + V to paste)
``` 
PATH=$PATH:$HOME/.local/bin/ 
```
4. Press escape and type `:wq` and press enter to exit vim
5. Enter the following command to successfully add it to $PATH
```
$ source ~/.bashrc
```
If `dts challenges info` doesn't run, make sure
1. You added your account to the docker group using the command above
2. You set your docker username and password using 
```$ docker login -u <YOUR DOCKER USERNAME>```


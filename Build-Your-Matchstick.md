To build up your Matchstick, please get the source code of Matchstick at first:
#### Get start
Clone the flingone B2G repository, use git:
```
git clone git://github.com/flingone/B2G-FlingOne.git
```
#### Config to fetch source code
After cloning, cd into the B2G directory to config for the Matchstick and fetch source code:
```
cd B2G-FlingOne
BRANCH='matchstick' ./config.sh -d rk30sdk # matchstick based on jb, development on going
BRANCH='matchstick' ./config.sh -d rk30sdk-kk # matchstick based on kk, development on going

# if the default repo project unavailable
BRANCH='matchstick' REPO_INIT_FLAGS='--repo-url=git://github.com/flingone/git-repo.git' ./config.sh -d rk30sdk
BRANCH='matchstick' REPO_INIT_FLAGS='--repo-url=git://github.com/flingone/git-repo.git' ./config.sh -d rk30sdk-kk
```
And if you would like to build up pure Firefox OS without Matchstick's features on the dongle:
```
./config.sh rk30sdk       # pure B2G based on Gonk 4.2, stable.
./config.sh rk30sdk-kk    # pure B2G based on Gonk 4.4.2, development on going
```
#### Building
To build B2G, use the build.sh tool:
```
./build.sh
``` 
#### Flashing
After build completed, simply type:
```
./flash.sh
```
This command will generate the image files, and give you the instructions on how to flash your device.

***
Or you may want to build and flash individual module:
```
./build.sh gecko
./flash.sh gecko
# Or
./build.sh gaia
./flash.sh gaia
````
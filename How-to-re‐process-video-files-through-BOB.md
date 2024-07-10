There might very well be a requirement to run existing video files through BOB, this wiki article has been written to try and help with this. It assumes you have already cloned the bobinstall repo and that you are running on Ubuntu.

Run the following command line commands from the bobinstall folder.

Take a backup of the demo docker compose file
```
cp ./docker/docker-compose-demo.yaml ./docker/docker-compose-demo.bak
```

Edit the docker-compose-demo.yaml file using GEdit
```
gedit ./docker/docker-compose-demo.yaml
```
Add the following entry to line 36. Please ensuring you match the spacing indentation (- need to line up) yaml can be a little fiddly regarding this.
```
      - ${PWD}/assets/:/workspaces/bobcamera/src/ros2/assets/
```

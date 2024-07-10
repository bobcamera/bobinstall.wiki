There might very well be a requirement to run existing video files through BOB, this wiki article has been written to try and help with this. It assumes you have already cloned the bobinstall repo and that you are running on Ubuntu.

Run the following command line commands from the bobinstall folder.

Take a backup of the demo docker compose file
```
mv ./docker/docker-compose-demo.yaml ./docker/docker-compose-demo.bak
```

Copy your docker compose file to the demo compose file
```
cp ./docker/docker-compose.yaml ./docker/docker-compose-demo.yaml
```


Edit the docker-compose-demo.yaml file using GEdit 
```
gedit ./docker/docker-compose-demo.yaml
```

Add the following entry to line 36. Please ensuring you match the spacing indentation (- need to line up) yaml can be a little fiddly regarding this.
```
      - ${PWD}/videos/:/workspaces/bobcamera/videos/
```

Save and close your edits using GEdit.

Copy your videos into a videos folder located in the bobinstall folder. That is what we are pointing to above. ${PWD} means the present working directory, which should be bobinstall and then we should have a videos folder in there containing all of your videos you would like to process.

Once all the videos are copied, we then need to update the .env file so from the command line type: 
```
gedit ./.env
```

Ensure ***BOB_SOURCE*** is set to ***'video'*** i.e. ```BOB_SOURCE="'video'"```

Update the ***BOB_VIDEOS*** to point to your video:
```
BOB_VIDEOS="/workspaces/bobcamera/videos/video1.mp4"
```
The ***BOB_VIDEOS*** list is delimited by ***;*** so if you have 2 videos it would look something like this:
```
BOB_VIDEOS="/workspaces/bobcamera/videos/video1.mp4;/workspaces/bobcamera/videos/video2.mp4"
```


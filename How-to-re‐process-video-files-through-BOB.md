There might very well be a requirement to run existing video files through BOB, this wiki article has been written to try and help with this. It assumes you have already cloned the bobinstall repository and that you are running on Ubuntu.

Run the following command line commands from the bobinstall folder.

### Changes needed for video re-processing

1. Take a backup of the docker compose file
```
cp ./docker/docker-compose.yaml ./docker/docker-compose.bak
```

2. Take a backup of your .env file
```
cp ./.env ./.env.bak
```

3. Edit the docker-compose.yaml file using GEdit 
```
gedit ./docker/docker-compose.yaml
```

4. Add the following entry to line 40. Please ensuring you match the spacing indentation (- needs to line up) yaml can be a little fiddly regarding this.
```
      - ${PWD}/videos/:/workspaces/bobcamera/videos/
```

6. Save and close your edits using GEdit.

7. Create a videos folder
```
mkdir videos
```

8. Copy your videos into a videos folder located in the bobinstall folder. That is what we are pointing to above. ${PWD} means the present working directory, which should be bobinstall and then we should have a videos folder in there containing all of your videos you would like to process.

9. Once all the videos are copied, we then need to update the .env file so from the command line type: 
```
gedit ./.env
```

10. Ensure ***BOB_SOURCE*** is set to ***'video'*** i.e. ```BOB_SOURCE="'video'"```
Update the ***BOB_VIDEOS*** to point to your video:
```
BOB_VIDEOS="/workspaces/bobcamera/videos/video1.mp4"
```

11. The ***BOB_VIDEOS*** list is delimited by ***;*** so if you have 2 videos it would look something like this:
```
BOB_VIDEOS="/workspaces/bobcamera/videos/video1.mp4;/workspaces/bobcamera/videos/video2.mp4"
```

12. Run Bob and select either the "d" or "e" option
```
./run.sh
```

### Rollback

#### When you are done to reset your environment do the following:

1. Delete the changed docker compose file:
```
rm -f ./docker/docker-compose.yaml
```
2. Restore the backup docker compose file:
```
cp ./docker/docker-compose.bak ./docker/docker-compose.yaml
```
3. Delete the changed .env file:
```
rm -f ./.env
```
4. Restore the backup docker compose file:
```
cp ./.env.bak ./.env
```
5. Delete the videos folder with all the videos (optional):
```
rm -rf ./videos
```
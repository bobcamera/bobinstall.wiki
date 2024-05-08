#### This is an advanced feature.

Even though we do not currently advertise or really support USB cameras, BOB will work with a USB camera if that is all you have. I think this also mainly applies to Linux, its not something anyone has tried on Windows. It will be up to you to get your USB camera working on Linux but once its working and you can reference it as a device i.e. /dev/video0 you should be able to get it running in Bob.

This page will point to usb camera with index **0** as an example.

You will need to map the device into the bob container using the device syntax below: 
```
  bob:
    image: bobcamera/bob-ros2-prod:1.2.16
    #user: ${MY_UID}:${MY_GID}
    extra_hosts:
      - "host.docker.internal:host-gateway"
    devices:
      - /dev/video0:/dev/video0       
    ports:
      - "9090:9090"
```
Note the following addition.
```
    devices:
      - /dev/video0:/dev/video0  
```
This should be added to the "docker-compose.yaml" file located in the docker folder if you launch using the default option.

Your .env file should be updated to use the "'usb'" source and then the camera id needs to point to the the same camera index as your device pointer i.e. /dev/video"index". 
```
BOB_SOURCE="'usb'"
BOB_CAMERA_ID=0
```

Once you have done this, you should be able to run ./run.sh and it will hopefully display the camera feed from your USB camera.
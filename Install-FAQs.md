### 1) I can't find those test recordings the YouTube videos refer to?

- If you are looking for the test recording when you run BOB, please ensure when you run ```./run.sh``` you select option "t" for Test. Default mode will map your recordings folder from the Bob container into the Web container whereas with the Test option, this volume mapping is skipped. Test mode's purpose is to allow you to explore the application and recordings without having a camera hooked up.


### 2) I verified that my username, password, and RTSP URL are correct but BOB's UI doesn't show the stream from my camera. What am I doing wrong?

- Does your password contain one or more "@" symbols by chance? There is a known issue with user passwords containing @. We're working to fix this in future versions, but please consider using other special characters for the time being. There is a multitude to choose from.

### 3) Which run mode should I pick from the following list of options "d(efault), e(xcl rstudio), t(est) or h(eadless)" when running Bob?

[Please see](https://github.com/bobcamera/bobinstall/wiki/Running-modes-%E2%80%90-d(efault),-e(xcl-rstudio),-t(est)-or-h(eadless))

- I would always suggest going with the **d(efault)** option, unless you have no interested in using RStudio, then go with **e(xcl rstudio)**.
   - **Default** - This is the suggested option. 
     - It loads and runs the BOB, Web and RStudio containers.
     - It takes it configuration from the .env config file.
     - It loads all the ROS2 nodes required for the application to be used via the Web Gui as well as RStudio. 
   - **Excl RStudio**
     - It loads and runs the BOB and Web containers, it does not run the RStudio container so RSudio will not be available. 
     - It takes it configuration from the .env config file.
     - The RStudio container is rather large so if you are running on a system where space is an issue or your download speed is not that great, or you have no desire to do data analysis on the recordings using RStudio, then pick this option. 
   - **Test**
     - It loads and runs the BOB, Web and RStudio containers. 
     - It does not take it configuration from the .env config file.
     - The test option runs a "well know configuration" as it does not depend on any variables defined in the .env file. 
     - **NOTE:** This mode's purpose is to test the software stack and also if you want to run BOB just to test it out. It loads the test videos into the Web GUI so you can explore the features available, look at the heatmaps, try and see how you would inspect a recording etc. 
     - If you are not able to run Bob and think that there is something wrong with your install, try test mode, if that works then its very likely you only have an issue in your .env config file so double check that. 
   - **Headless**
     - Loads and runs the BOB container only. 
     - It takes it configuration from the .env config file.
     - This is an experimental mode of running. It does not load any of the nodes that support or are required by the Web Gui. It is only suitable if all you want is the recording output folders. 
     - It does expect that you have already defined both a detection and privacy mask as you are not able to define either it when running in this mode as the Web Gui is not available.
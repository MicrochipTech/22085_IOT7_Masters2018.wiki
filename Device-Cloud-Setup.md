We will be using Google IoT core as the device cloud. Setting up the device cloud includes the following steps.

## 1. Account Creation
* Create a [Google Account](https://accounts.google.com/SignUp?hl=en)
* Navigate  to [cloud console](https://console.cloud.google.com) and click 'Click Try For Free'
* Select region, accept ToS and Click “start my free trial”

## 2. Project Creation
* Go to the dashboard and create a new project

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/002-createProject.jpg)

* Enter a  project name and create the project

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/003-EnterProjectName.png)

## 3. Registry creation
* Once project is created,  navigate to "IoT Core"

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/004-searchIoTCore.jpg)

* Click Enable API to get started and click on "Create a device registry" and enter the required details. In this case, we are selecting `us-central1` as the region.

*Leave HTTP and MQTT enabled.

* For default topic, create a topic named `events` (this is required by the Firmware)

* Leave out the optional topics

* Click “Create”
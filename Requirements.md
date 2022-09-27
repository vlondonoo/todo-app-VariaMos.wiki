## Requirements
To execute and use the to-do project, you need to install the next tools:
* Docker
* Variamos 
* VariaMosComponentManagement

## Installation
### 1. Docker
Download and install Docker following the instructions from the official website (info [here](https://docs.docker.com/engine/install/)).

### 2. VariaMos
Install the SPL tool VariaMos with docker, for this, run the command `sudo docker run -d -p 80:80 --name variamos-front danielgara/variamosfrontdeployment` in the terminal.

After the installation, navigate to localhost:80 in the browser and it should look like this:

![image](https://user-images.githubusercontent.com/31322102/125554159-08ffa12f-bd86-4ceb-8217-7437fa4164b8.png)

### 3. VariaMosComponentManagement plugin
Install the external plugin of VariaMos called **VariaMosComponentManagement**, running in the terminal the command `sudo docker run -d -p 8081:8081 --name variamos-cm danielgara/variamoscomponentdeployment`.
This is a tool, which will allow to assemble the to-do project components, and also to derivate applications (SPL products). More info [here](https://github.com/VariaMosORG/VariaMosComponentManagement).
This guide will walk you through setting up the necessary environment for this program to work.
This guide is written for `WhisperingNova v1.0` if you think there's a version mismatch, write to us, or create an issue

---
### 1) Install Python
- You can read [this](https://github.com/NONAN23x/WhisperingNova/wiki/Getting-Python) to get Python installed

### 2) Set up Docker
- Get docker up and running on your computer. [read this](https://github.com/NONAN23x/WhisperingNova/wiki/Installing-Docker)

### 3) Clone the repository
- Run this command on your preferred Terminal/CommandPrompt/Shell
```
git clone https://github.com/NONAN23x/WhisperingNova
```
- Above command will download the project to your computer, A new folder called `WhisperingNova` will be created, navigate to this folder using command line
`cd WhisperingNova`

### 4) Initialize Docker Images, (Only need to do this once, and they will persist across boots)
- Make sure you are in the project folder, (inside WhisperingNova), and now issue the following command to run the required docker images
```
docker-compose up -d
```

### 5) Install required python dependencies
- Make sure you are in the correct folder, and the file `requirements.txt` is present. Now you may manually install the modules using `pip`, or you want to automate the process run the following command
```
pip install -r requirements.txt
```

## Setup is complete now, to run the program:
(I assume you are using VS Code, or PyCharm, because they have a dedicated play button to run a python file)
- Run `app.py`
or if you prefer this way, mark as executable and then simply, like a nerd:
`./app.py`

### (Optional)
If you do not have python installed, or simply do not want to open up a folder for it, you may read to the [releases](https://github.com/NONAN23x/WhisperingNova/releases) section and install a built application for your system.
There also will be a docker.yml file, so yeah you need to have at least docker running for this version, After docker has finished pulling and the containers are started, open the exe and complete the setup, also make sure to install the application on desktop or documents folder, but not on Program Files or Program File (x86) if it asks for it


### Docker comes in a GUI called Docker Desktop for Windows and MacOS only, and on Linux, we do not make use of graphical applications often so we do not have that kind of software, we only rely on the terminal, so the docker installation setup for this guide will be focused entirely on the command line.
---

# Installation

## Linux
We need two pieces of software, a docker engine, and a docker-compose service to get it spun up fast and automatically on boot

#### Debian-Based Distros (Ubuntu/Pop!_OS/Kali/Mint/Elementary/etc)
```
sudo apt install docker.io    # docker engine
sudo apt install docker-compose    #docker compose service
```
#### Arch-Based Distros (Manjaro/Endeavour/etc)
```
sudo pacman -Syu docker
sudo pacman -S docker-compose
```
---

## Windows
You will need Docker Desktop, and Windows Subsystem for Linux (WSL2) for the program to work.
Make sure your system is updated to the latest version of Windows 10/11

Install Docker Desktop from this [page](https://www.docker.com/)

After completion, Run the following command in your terminal of choice
```
wsl --update
wsl --install
```
Now wait for the setup to complete, if that does not work, try this [guide](https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10)

---

## Mac
```
brew cask install docker
```

---

# Running Docker

While inside the project repository:
```
docker-compose up -d
```
## After a vanilla (Ubuntu) install do the following to install the required Nvidia drivers if you have an Nvidia GPU and want to use that.

```
sudo apt update && sudo apt upgrade && sudo apt install curl
```
```
sudo ubuntu-drivers install
```

### Check what version of CUDA is installed, we need a minimum of 12.5.

```
nvidia-smi
```

### If you have an earlier version i.e. 12.5 < follow the following steps to uninstall the older version and install  > 12.5.

### As per this guide: https://github.com/oddmario/NVIDIA-Ubuntu-Driver-Guide

### Uninstall Nvidia driver 535 

```
sudo apt-get remove --purge '^nvidia-.*'
sudo apt autoremove
reboot
```

### Install Nvidia driver 555 

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update 
sudo apt install nvidia-driver-555
sudo reboot
```

### Check what version of cuda is installed, we need a minimum of 12.5

```
nvidia-smi
```

## You will need the following steps if you want to run Bob and have it use CUDA.

### Docker
```
# Check if Docker is installed
if command -v docker &> /dev/null; then
    echo 'Docker is already installed, skipping.'
else
    echo 'Docker is not installed, installing...\n\n'
    curl -fsSL https://get.docker.com -o get-docker.sh
    sudo sh get-docker.sh
    printf '\nDocker installed successfully\n\n'

    printf 'Waiting for Docker to start...\n\n'
    sleep 5

    printf 'Adding user to the docker group...\n\n'
    sudo usermod -aG docker $USER
fi
```

### Docker Compose (I think docker compose is now bundled with the install above)

```
# Check if Docker Compose is installed
if command -v docker compose &> /dev/null; then
    echo 'Docker Compose is already installed, skipping.'
else
    echo 'Docker Compose is not installed, installing...\n\n'
    mkdir -p ~/.docker/cli-plugins/
    COMPOSE_VERSION=$(curl -s https://api.github.com/repos/docker/compose/releases/latest | grep 'tag_name' | cut -d\" -f4)
    curl -SL https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
    chmod +x ~/.docker/cli-plugins/docker-compose
    printf '\nDocker Compose installed successfully\n\n'
fi
```

### Nvidia Container Toolkit

```
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo sed -i -e '/experimental/ s/^#//g' /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### Errors

If you get this error, "Error response from daemon: could not select device driver "" with capabilities: [[gpu]]." then reinstall the Nvidia Container Toolkit
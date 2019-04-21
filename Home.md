# 1. Install NVIDIA Graphics Driver
Download runfile from[NVIDIA Website](https://www.nvidia.com/object/unix.html)

````
sudo chmod +x NVIDIA-Linux-x86_64-418.43.run #下載完的檔案要改成可執行的狀態才可run
sudo apt update
sudo apt install gcc make
./NVIDIA-Linux-x86_64-418.43.run
sudo reboot ＃安裝完要重新開機
````
# 2. Install Docker
[Ｇet Dcoker CE](https://docs.docker.com/install/linux/docker-ce/ubuntu/) for Ubuntu
### 2-1. Set Up The Repository
詳細安裝步驟參考[官網](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
 
### 2-2. Install Docker CE
`````
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io #Install the latest version of Docker CE 
sudo usermod -aG docker $USER  #將目前的Linux使用者加至「docker」群組內,之後指令就不用加sudo
sudo reboot #設定完後重新啟動
sudo docker run hello-world  #執行Hello World容器來測試Docker CE有無安裝成功
`````
# 3. Install NVIDIA Docker 2
Get [NVIDIA Docker 2](https://github.com/NVIDIA/nvidia-docker)
```````````
# Add the package repositories
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update

# Install nvidia-docker2 and reload the Docker daemon configuration
sudo apt-get install -y nvidia-docker2
sudo pkill -SIGHUP dockerd

# Test nvidia-smi with the latest official CUDA image
docker run --runtime=nvidia --rm nvidia/cuda:9.0-base nvidia-smi
```````````
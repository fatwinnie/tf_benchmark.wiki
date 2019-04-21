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
`$ sudo apt-get update`
### 2-2. Install Docker CE
`$sudo usermod -aG docker $USER  #將目前的Linux使用者加至「docker」群組內,之後指令就不用加sudo`
`sudo reboot #設定完後重新啟動`
# 3. Install NVIDIA Docker 2


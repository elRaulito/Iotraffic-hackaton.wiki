If you want more detailed informations regarding keepy, check the official page [here](https://github.com/iot2tangle/Keepy).
The following information comes from the official documentation:

## Preparing the system

Assuming you are on a fresh VPS you will need to install Git, Nodejs, NPM and Mysql. Feel free to skip those you know are already installed on your system.

```
sudo apt update
sudo apt install git nodejs npm mysql-server
```
Next, we will secure our Mysql Server. Here you will be able to define your user password, which will be needed later. You should answer "Yes" to most of the questions the script will do in order to get a secure/clean Mysql Server.

`sudo mysql_secure_installation`

By default, Keepy runs on the port 3002. We found that some Raspberries do not have that port available, so if you are going to be using the default port you may want to be sure it is open. Install ufw, enable it and allow traffic on the port 3002. If you are installing Keepy on a VPS, this step is not needed.

```
sudo apt-get install ufw
sudo ufw enable 
sudo ufw allow 3002
```
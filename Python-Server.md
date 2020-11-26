## Installation<br>

### 1. Operating system:<br>
To run the Python server you need an Ubuntu operating system (we recommend Ubuntu 18.04).<br>
<br>
To follow this instruction you need to use the command line terminal.<br>

### 2. Install Streams Gateway:<br>
First you have to install the HTTP streams Gateway and the Keepy software from the IOT2Tangle repository. <br>
You will find detailed installation instructions here:<br>
[Link to Streams-http-gateway](https://github.com/iot2tangle/Streams-http-gateway) <br>
[Link to Keepy](https://github.com/iot2tangle/Keepy)
<br>

### 3. Install Pip:<br>
It is possible that you have to install pip at first:<br>
"sudo apt update"<br>
"sudo apt install pip"<br>
More information about pip here:<br>
[Install pip](https://realpython.com/what-is-pip/)

### 4. Install virtual environment:<br>
Next step is to create a virtual python environment with python 3.6.<br>
"pip install virualenv"<br>
"python3 –m venv <your_virtual_env_name>"<br>
You will find further informations about a virtual environment here:<br>
[Setup virtual python virtual environment](https://docs.python.org/3/tutorial/venv.html) <br>


### 5. Download project:<br>
"git clone https://github.com/Limi11/LicensePlate2Tangle_Server"<br>
Now you have to clone the our Server repository:<br>
[Link to LicensePlate2Tangle_Server repository](https://github.com/Limi11/LicensePlate2Tangle_Server)

### 6. Start virtual environment:<br>
Start your virtual environment:<br>
Go into your virtual env folder: <br>
"cd <your_virtual_env_name>/bin" and enter:<br>
"source activate"<br>
Now you can leave the folder. In the terminal you will see that the environment is activated. In the terminal you will see "<your_virtual_env_name> $ ..." on the left side.<br>

### 7. Install IOTA module for python:<br>
You need to install the python iota module:<br>
"pip install pyota" <br>

### 8. Install git:<br>
"apt-get install git"<br>
[Information about git](https://git-scm.com/book/de/v2)

### 9. Download and init project:<br>
Go into the desired path were you want to put the server program in and download the LicensePlate2Tangle_Server Repository:<br>
https://github.com/Limi11/LicensePlate2Tangle_Server <br><br>
Go into the folder and open the "init.txt" file: <br>
{"HOST":"0.0.0.0",
 "PORT":"65432",
"SEED":"JBN9ZRCOH9YRRGSWIQNZWAIFEZUBDUGTFPVRKXWPAUCEQQFS9NHPQLXCKZKRHVCCUZNF9CZZWKXRZVCWQ",
 "Auto_Run_Gateway": "False",
 "ParkingMeters":[
     {"ID":"E24F43FFFE44C3FC","Location":"48.9667,9.1333"},
     {"ID":"PM2","Location":"48.9385144,8.955217"}
  ]
}
-	Set your HOST address <br>
-	Set the PORT you want to use <br> 
-	Set a SEED for your Server <br>
-	Choose if you want to autostart Keepy & streams-HTTP-Gateway <br>
-	Set your Device IDs & Location (you must use the LORA device SN number!) <br>

Note: You can add as many ParkingMeters as you want. The Device IDs must also be set in the HTTP Gateway (they must be the same!). Lock into the installation instruction of the streams HTTP Gateway, there is also a init file. If you want to set Auto_Run_Gateway True, then you have to put the Keepy and the streams-HTTP gateway folders in the LicensePlate2Tangle_Server project folder.<br>

If you have the script on running on a server you need to open the port you have choosed. If you want to try the Gateway on your computer you need to open the port on your rooter and use portforwarding. <br> 

### 10. Start program:<br>
To start the program run:
python3 ./gateway.py<br>


![](https://i.postimg.cc/kX0mJ2PC/12.jpg)
<br>
Congratulation !!




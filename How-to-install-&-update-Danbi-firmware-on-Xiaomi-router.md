> **This Wiki page is written based of "Xiaomi router 4A Gigabit Chinese version, if your router is EU version, then use danbi_mir4ag_invasion_EU branch"**

# How to install & update Danbi firmware
- If you are using Docker
  - Build Docker image by using "docker build" command
  ```
  $ docker build -t openwrtinvasion https://github.com/jychoi-danbi/OpenWRTInvasion.git#danbi_mir4ag_invasion
  ```
  - Connect Xiaomi router to PC with LAN cable(Serial-USB cable is optional)
  - Check IP by using "ipconfig" command on PC(Default IP is "192.168.31.1")
  - Run Docker image by using "docker run" command
  ```
  $ docker run --network host -it openwrtinvasion
  ```
  - Wait about 5 minutes to update Danbi firmware
- If you are using Python
  - Install requirements by using "pip3 install" command
  ```
  pip3 install -r requirements.txt
  ```
  - Connect Xiaomi router to PC with LAN cable(Serial-USB cable is optional)
  - Check IP by using "ipconfig" command on PC(Default IP is "192.168.31.1")
  - Run Python file by using "python3" command
  ```
  python3 remote_command_execution_vulnerability.py
  ```
  - Wait about 5 minutes to update Danbi firmware
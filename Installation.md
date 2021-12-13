Make sure pip3 and python3 are installed before starting. Then run the following:

1. `sudo pip3 install -r requirements.txt`
2. `sudo python3 src/main.py`

In order to run the script on startup, use the following commands:

1. `sudo systemctl enable led_control`
2. `sudo systemctl start led_control`

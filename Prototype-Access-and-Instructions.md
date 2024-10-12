## Python
1. Download the required packages using `python -m pip install pygame pyserial`.
2. If you're on Windows, search for and open "Device Manager" to check the ports.
* ![image](https://github.com/user-attachments/assets/c2bd94f3-81cb-4ded-a3a1-6d2682410539)
3. On Mac or Linux, use the command `dmesg | grep tty`.
4. Ensure both Arduinos are connected to your device.
5. Once connected, check again; the two new devices that appear will be the COM numbers for the Arduinos.
6. Ensure you're in the correct directory with `cd cox`.
7. Edit drum.py to ensure the COM port matches the incoming device.
8. Save the changes.
9. Run the file using `python new.py`.

## Unity
1. record your rowing session with the Arduino
2. replace the file `Unity/VizProject_v0/Assets/output.txt` with the output of your session

## Arduino
1. connect ultrasound sensor and LED light on the port according to the script
2. stick the device on the back of the rowing machine
* ![image](https://github.com/user-attachments/assets/c553b586-9391-4c3e-826d-7e039c5eb5ba)

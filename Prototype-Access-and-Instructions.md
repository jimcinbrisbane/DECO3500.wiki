## Python
Step 1:
1. download the required packages `python -m pip install pygame pyserial`
2. if it's windows, search and open "device manager" and check the ports
![image](https://github.com/user-attachments/assets/c2bd94f3-81cb-4ded-a3a1-6d2682410539)
3. if it's mac or linux, use `dmesg | grep tty`
4. make sure both Arduino connected to your device
5. now that they're connected, check again, the 2 new device that pop up is the com number for the ardunios
7. make sure you're in the right directory `cd cox`
8. edit the drum.py and make sure the com port matches the incoming device
9. save
10. run file `python drum.py`
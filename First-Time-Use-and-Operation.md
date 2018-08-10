## Set up for Use

The best way to use the meter is to connect the raspberry pi to a monitor using an hdmi cable. Connect a mouse and keyboard to the raspberry pi to begin using it. Your monitor should recognize the raspberry pi and start using raspberian, the raspberry pi’s os.

![](https://github.com/INFERLab/AC_Waveform_Meter/blob/master/images/Documentation%20Pictures/IMAG1645.jpg)

To begin the data collection process, open up a terminal window in linux and then head to documents/AC_Waveform_meter/src/. 

`cd documents/AC_Waveform_meter/src/` 

From there type in `make` as the next command. This uploads the meterfile to the meter from the raspberry pi and the meter will start continuously collecting data.

Use `sudo cat /dev/tty/AMA0`to directly view the raw data. This allows root permission to view the tty AMA0 port, which is where the data is being collected from. 

To graph the data use, `python data_collection.py` from the terminal window.This python file takes data coming into the ttyAMA0 port and graphs a single wave of the data. 
## Set up for Use

The best way to use the meter is to connect the raspberry pi to a monitor using an hdmi cable. Connect a mouse and keyboard to the raspberry pi to begin using it. Your monitor should recognize the raspberry pi and start using raspberian, the raspberry pi’s os.
 
To begin the data collection process, open up a terminal window in linux and then head to documents/AC_Waveform_meter/src/. From there type in "make" as the next command. This uploads the meterfile to the meter from the raspberry pi and the meter will start continuously collecting data. 

To directly view the raw data, type "sudo cat /dev/tty/AMA0". This allows root permission to view the tty AMA0 port, which is where the data is being collected from. 

To graph the data, type python data_collection .py, This file takes data coming into the ttyAMA0 port and tries to graph a single wave of the data. 
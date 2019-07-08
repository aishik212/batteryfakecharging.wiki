Welcome to the batteryfakecharging wiki!
A simple script to emulate battery charging and discharging on android devices

<b>REQUIREMENTS:</b>You will need adb installed and a linux system to run the bash commands.<br><br>
you can download and install ADB from here [https://www.xda-developers.com/install-adb-windows-macos-linux/](XDA - ADB instruction)<br><br>
<b>INSTRUCTIONS:</b>clone the project go to the project folder


***

# To emulate charging 
enter  <br>
`./btestcharging.sh 5`  <br>
on the terminal where 5 in the amount of time to wait to change battery level you can set the value of 5 to any time you want then press Y to start the test.
![](https://i.imgur.com/8bwseOp.png)

![](https://i.imgur.com/NdIO1ea.png)

***

# To emulate discharging 
enter <br>
`./bdischarging.sh 5`<br>
on the terminal where 5 in the amount of time to wait to change battery level you can set the value of 5 to any time you want then press Y to start the test.
![](https://i.imgur.com/5lOiq05.png)

![](https://i.imgur.com/Mpagjby.png)
***
# To emulate discharging 
enter <br>
`adb shell dumpsys battery reset`<br>
on the terminal to reset the test
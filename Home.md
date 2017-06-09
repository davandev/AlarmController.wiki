## Installation 
The application is designed for a ~4-5 inch screen, it should work on bigger screens though.<br> 
I took an spare android phone running android 4.4.x. which I had at home, performed a factory reset and configured it with a new android user account. To install the app you have to enable installation of unknown sources in your phone. 

## Initial Configuration
The application requires some initial configuration before it can be properly started.

Press options button on your phone to display menu, then select 'settings'. (The settings menu is protected with a pincode, the default pincode is '1234'.)<br>
### Application settings

* **Keypad id** : Id of the keypad, used when sending telegram messages.<br>
* **Escape time** : Sets the count down timer when arming alarm<br>
* **Pincode for settings menu** :Pin code to protect settings menu from unauthorized access.<br>
* **Camera** : Enable front camera to take picture at disarm<br>
Currently pretty useless since the picture is stored on device only...<br>
* **Wakeup screen** : Wakes up the screen at received events.<br>
   _Enable wakeup screen_ The WakeUp service will start a webserver (on port 8080) and listen for wakeup requests (/WakeUp). At reception of a request the screen will wakeup. In the Fibaro system you need to configure a scene that will trigger a request when a motion detector or a door sensor is breached<br>

* **Telegram settings**<br>
 _Enable sending of Telegram messages_ : Will enable sending telegram messages when disarming the alarm.<br>
 _Telegram token_ : The telegram token<br>

* **Battery settings**<br>
 _Enable charging control_ : Enable control of charging, the idea is to automatically turn on/off the phone charger, this is done with by having the charger in a power plug (for example Fibaro wall plug) and to invoke scenes on Fibaro system to turn the charger on/off.<br>
 _Run scene at low battery level_ : Run a fibaro scene when battery level of the phone is low.<br> 
 _Run scene at high battery level_ : Run a fibaro scene when battery level of the phone is high.<br>

### Fibaro settings menu
* **Fibaro server address** : Add the ipaddress to your Fibaro server.
* **Configure user** : You need to add at least one default user. <br>
  _Fibaro username_ :Needs to match an existing username in your fibaro system.<br>
  _Fibaro password_ :Needs to match the password of your selected username. <br>
  _Pincode_ :Free to pick whatever, it is only used on the phone to authenticate when disarming the alarm. <br>
  _Telegram ChatId_ : The Telegram chatid. 
  _Default user_: At least one user has to be configured as 'default user', the username and password of the default user will be used to fetch the current status of the alarm.<br>
* **Fibaro global variable Alarm Type**<br>
The variable needs to be configured as a global variable in the Fibaro system and should reflect the different type of alarms.<br>
Only two different protection types are currently supported (Alarm and Shell).\n Alarm = All devices are armed (door/window/motion sensors)\n Shell = Only the outer shell are armed (door/window sensors)<br>
  _Global variable that gives the current alarm type_ : The name of the global variable in the fibaro system that holds the alarm type.<br>
  _Value during active alarm_ : The value that alarm type returns when the alarm is active.<br>
  _Value during active perimeter alarm_ : The value that the alarm type returns when the perimeter/shell protection is active<br>
* **Fibaro global variable Alarm State**<br>
The variable needs to be configured as a global variable in the Fibaro system and should reflect the different type of alarm states. (For example disarmed/disarming/armed/arming/breached)<br>
_Global variable that gives the current alarm type_ : The name of the global variable int the fibaro system that holde the alarm state.<br>
_Armed state value_ : Value that the alarm state variable will have when the alarm is armed.<br>
_Disarmed state value_ : Value that alarm state variable will have when the alarm is disarmed.<br>
_Breached state value_ : Value that the alarm state variable will have when the alarm is breached.<br>

###Fibaro server settings
Settings when arming/disarming is performed directly via Fibaro system.<br>
_Control via Fibaro server_ : Enable arming/disarming directly towards Fibaro system.<br>
_Virtual device id_ : The Fibaro id of the virtual device that arm/disarm alarm.<br> 
_Button id to arm shell protection_ : The virtual device button id for arming shell/perimeter alarm.<br> 
_Button id to disarm shell protection_ : The virtual device button id for disarming shell/perimeter alarm.<br>
_Button id to arm alarm_ : The virtual device button id for arming alarm.<br>
_Button id to disarm alarm_ : The virtual device button id for disarming alarm.<br>

###External server settings
Settings when using an external server to perform pincode authentication and arming/disarming the Fibaro alarm.<br>
_External server_ : Enable use of an external server for arming/disarming the Fibaro alarm.<br>
_External server address(:port)_ : The ipaddress and port to the external server.<br>
_Arm shell url_ : The external server uri for arming the shell/perimeter alarm.<br>
_Disarm shell url_ : The external server uri for disarming the shell perimeter alarm.<br>
_Arm alarm url_ : The external server uri for arming the alarm.<br>
_Disarm alarm url_ : The external server uri for disarming the alarm.<br>

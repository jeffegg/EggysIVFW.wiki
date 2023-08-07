### WORD OF CAUTION
* Use of this FW and SW is at your own risk. I do not guarantee your valve will work ever again, and if using on a pool there is not a catastrophic failure.
* I recommend not to use this on any live pools until we get some feedback!
* ** Again this is alpha quality FW/SW and I will not be able to promise this will not cause issues**

### Requirements
* Pentair IntelliValve® Valve Actuator connect - currently only support 1 valve with new FW.
* 24VAC power supply for valve
* Raspberry pi
* RS485 adaptor

### Base Setup
* Setup Nixie controller for  njsPC, dashPanel, and REM. You can find setup instructions on the njsPC wiki like this [one](https://github.com/tagyoureit/nodejs-poolController/wiki/DIY-Standalone-Nixie-Pool-Controller).
* Use custom njsPC from here: https://github.com/jeffegg/nodejs-poolController
* Use custom dashPanel from here: https://github.com/jeffegg/nodejs-poolController-dashPanel
* Connect Yellow and Green wires from valve to RS485 adaptor. Green is RS485-, Yellow is RS48S+

### Loading Valve FW
* With njsPC, dashPanel and REM started verify you can see the following in the logs on the raspberry pi for njsPC.
  * You should see something like this in your log file, your UUID will be different than mine, and each valve should be unique:
<img width="530" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/732fc98e-ff32-4f2b-bbe0-dd2fc1ca37c7">

  * Note the UUID for later.
  * If you do not see the Hail Seen(82) from valve with Pentair FW: message check your rs485 connections, etc. Stop and fix now!
* Stop njsPC (I use PM2 so I do pm2 stop njsPC)
* Download the FW and update tools:

```
mkdir fwupdate
cd fwupdate/
wget https://github.com/jeffegg/EggysIVFW/releases/download/v0.2.1/valveUpdater.zip
unzip valveUpdater.zip
wget https://github.com/jeffegg/EggysIVFW/releases/download/v0.2.1/EggysIVFW__master_c47e492_2023-07-23.default.hex
```
* Start a Python session (I'm using 3.9.2 version, but anything above 3.6 "should" work
python
* Run the following commands to burn the FW:
```python
import main`
fw_updater = main.FWUpdater()
fw_updater.fw_update_filename=r"EggysIVFW__master_c47e492_2023-07-23.default.hex"
fw_updater.setup(rs485_loc="/dev/ttyUSB0") # SET THIS TO YOUR RS485 adaptor location - If you don't know it, this should print it out for you
fw_updater.goto_fw_update_mode() # You must run this line while the blue mode led is flashing or rerun the above line.
```


* Your FW should now be flashing, this will take about 7 minutes. 
  * During this time the Blue Mode led will flash, and you will slowly see the RED position LEDS fill from 0 to 24. 
  * The LEDS may not fully fill (I don't use all FW space). 
  * When the script completes the RED position LEDs will turn off and just leave the blue led
* In the python console run:
```python
fw_updater.exit_fw_update_mode()
```
* The blue light will flash for about 15 seconds and all the position LEDs (Red) will be on. 
* You should boot back into Auto mode one the valve and be running my FW. 
* I recommend Power cycling the valve

### Using Intellivalve in njsPC
* Start njsPC (pm2 start njsPC is what I use)
* Once njsPSC starts up (this takes a bit of time), open njsPC logs
* Press the Save button and Red button on the Valve this should send out a Hail packet to njsPC with a bunch of info like below

<img width="906" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/78d4deb8-bdb0-46cd-8446-bcad27c9ffa6">


* And in the Valve menu in dashPanel you should see:

<img width="523" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/e3c0d4bb-7a45-4af2-be33-7541aed3fb3a">

* Set the circuit to something, I setup a new circuit called iValve beforehand. You should see something like below for the valve. Please verify the FW tag, branch, Git hash, and Date match.

<img width="578" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/93d26765-d18c-4fe3-abfc-410b0f006f96">


* The Endstops should match what was set previously on the valve and valve position and selected endstop should be accurate!
* Once the circuit has been set you can save the valve. This should move to provisioned mode and njsPC will now send periodic messages. After about 30 seconds the Green Auto light should slowly flash to show the valve is provisioned and communicating with njsPC!
* Congrats, your valve is now on the new FW. You should be able to customize the endstops in the valve menu. I'm working to add the circuit feature like pumps have to allow custom settings. Its there but not implemented. 
<img width="500" alt="image" src="https://github.com/jeffegg/EggysIVFW/assets/1361872/16d01749-d285-42c9-9848-029fd0be9fe0">

* Please let me know any feedback
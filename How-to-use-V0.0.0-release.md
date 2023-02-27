**Please use with caution, this FW and methods below may not work and may break your valve forever!**
Hex file can be downloaded here: https://github.com/jeffegg/EggysIVFW/releases/tag/v0.0.0

# How to communicate with this FW on the valve:
* The FW follows the standard Pentair Header packet format
  * 0xFF, 0x00, 0xFF, 0xA5
  * Protocol (Setting to 0x1)
  * Destination (Who this packet should be going to)
  * Source (Where this packet came from)
  * Command (What should this packet do)
  * Data Length (# of bytes that are transmitted post header)
  * Data (Data to be sent for the command, based on length above)
  * Checksum (All bytes except for the 1st three 0xFF, 0x00, 0xFF)

* Input Commands supported
  * VALVE_GOTO_0_POSITION
    * Function: Move valve to 0 position on the display. Left pipe is closed; if "middle" pipe is pointing at your chest
    * Command: 0x10
    * Data: None expected
  * VALVE_GOTO_24_POSITION
    * Function: Move valve to 24 position on the display. Right pipe is closed; if "middle" pipe is pointing at your chest
    * Command: 0x12
    * Data: None expected
  * VALVE_GOTO_MIDDLE_POSITION
    * Function: Move valve to 12 position on the display. All pipes are connected
    * Command: 0x14
    * Data: None expected
  * VALVE_SET_DEGREES
    * Function: Set a specific degrees from position 0 on the display. 
    * Command: 0x16
    * Data: Data: Single byte between 0x0 and 0x30. This will allow step sizes of about 3.75 degrees.
  * VALVE_GET_DEGREES
    * Function: Returns a packet with command VALVE_DEGREES. This contains the "degree" byte between 0x0 and 0x30, as well as the ADC values being read.
    * Command: 0x17
    * Data: None expected
  * VALVE_ENTER_MAINTENACE_MODE
    * Function: This should enter a mode where writes to change valves positions are dropped but reads will work. Only exit from this mode is to manually push the mode button back to Normal (green LED) mode.
    * Command: 0x40
    * Data: None expected
  * VALVE_RESET
    * Function: Reset this valve and this valve alone. This will reset the valve HW and take it back to the bootloader. Only useful to load new FW right now.
    * Command: 0xF1
    * Data: None expected
  * VALVE_GET_ADDR
    * Function: Valve will respond with a VALVE_ADDR that contains the valve UUID (unique per valve) and current RS485 bus address for this valve.
    * Command: 0xF7
    * Data: None expected
  * VALVE_SET_ADDR
    * Function: Sets the RS485 bus address of the device.
    * Command: 0xF8
    * Data: Needs 8 bytes of data:
      * 1st 6 are the unique ID of the device, 
      * 7th byte needs to be 0.
      * 8th (and final) byte is the address for the device.
  * VALVE_DEBUG
    * Function: Default disabled, but when set spews lots of valve position updates on the the RS485 bus.
    * Command: 0xE0
    * Data: 1 byte, and should be 0x0 or 0x20. 0x20 is the debug mode enable; 0 is default and disables debug messages.
  * VALVE_REMOTE_CONTROL
    * Function: Don't use; not supported correctly
    * Command: 0x20
    * Data: 1 byte
* Output Commands (sent by the valve):
  * VALVE_DEGREES
    * Function: Returns the valve angle and ADC.
    * Command: 0x06
    * Data:
      * Byte 0: Valve Angle (in value between 0x0 and 0x40-> in 3.75 degree increments)
      * Byte 1: 0
      * Byte 2: Upper ADC value
      * Byte 3: LowerADC value
  * VALVE_ADDR
    * Function: 
    * Command: 0x06
    * Data:
      * Byte 0: valve_uuid[0]
      * Byte 1: valve_uuid[1]
      * Byte 2: valve_uuid[2]
      * Byte 3: valve_uuid[3]
      * Byte 4: valve_uuid[4]
      * Byte 5: valve_uuid[5]
      * Byte 6: 0
      * Byte 7: RS485 Address of the valce
# Uploading FW
* You can use an ICD3 or ICD4 with the valve top open and there are 5 pins on the PCB used to program the PIC
* Or you can use the original FW Bootloader to write the FW:
  * You can try to use this python program to write the FW: https://github.com/jeffegg/IntelliValveFWUpdater
  * This is a quick program I used to upload FWs in the past; it should be able to enumerate/find the valve; setup the address, and burn the FW.
```python
import main
FWUpdater = main.FWupdater()
FWUpdater.fw_update_filename = r"<PATH to file>"
FWUpdater.setup() # This setups the valves addresses and resets, etc
# power cycle valve
# before exiting blue led flash mode run:
FWUpdater.goto_fw_update_mode()
# Power cycle the valve and new FW should run
```
**Nothing here is guaranteed to not brick your valve forever! Please use with caution**
### Requirements
* Pentair IntelliValve® Valve Actuator connect - currently only support 1 valve.
* 24VAC power supply for valve
* Raspberry pi
* RS485 adaptor

### Base Setup
* Setup Nixie controller for  njsPC, dashPanel, and REM. You can find setup instructions on the njsPC wiki like this [one](https://github.com/tagyoureit/nodejs-poolController/wiki/DIY-Standalone-Nixie-Pool-Controller).
* Use custom njsPC from here: https://github.com/jeffegg/nodejs-poolController
* Use custom dashPanel from here: https://github.com/jeffegg/nodejs-poolController-dashPanel
* Connect Yellow and Green wires from valve to RS485 adaptor. Green is RS485-, Yellow is RS48S+

### Loading Valve FW
* Stop njsPC for now
* 
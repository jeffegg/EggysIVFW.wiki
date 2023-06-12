# Packets Sent by Valve
### VALVE HAIL: VALVE_HAIL_MESSAGE
|HEADER|PROTOCAL|DESTINATION|SOURCE|COMMAND|DATA LENGTH|DATA|CHECKSUM|
|------|--------|-----------|------|-------|-----------|----|--------|
|0xFF00FFA5|0x1|0x15|VALVE ADDRESS|0x08|0x6|UUID_1 UUID_2 UUID_3 UUID_4 UUID_5 UUID_6 |CHECKSUM|

Sent for 5 minutes when RED + SAVE button on valve. Used to "onboard" a valve

### VALVE ADDRESS: VALVE_ADDR
|HEADER|PROTOCAL|DESTINATION|SOURCE|COMMAND|DATA LENGTH|DATA|CHECKSUM|
|------|--------|-----------|------|-------|-----------|----|--------|
|0xFF00FFA5|0x1|0x15|VALVE ADDRESS|0x22|0x1|VALVE ADDRESS |CHECKSUM|

Sent by Valve after: 
* VALVE_GET_ADDR
* VALVE_SET_ADDR as a confirmation

### VALVE UUID: VALVE_UUID
|HEADER|PROTOCAL|DESTINATION|SOURCE|COMMAND|DATA LENGTH|DATA|CHECKSUM|
|------|--------|-----------|------|-------|-----------|----|--------|
|0xFF00FFA5|0x1|0x15|VALVE ADDRESS|0x25|0x6|UUID_1 UUID_2 UUID_3 UUID_4 UUID_5 UUID_6 |CHECKSUM|

Sent for 5 minutes when RED + SAVE button on valve. Used to "onboard" a valve


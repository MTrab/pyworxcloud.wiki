Here you'll find the different supported methods (calls) you can use with this module.

Call | Description | Parameters
---|---|---
connect | Connect to a device | index: int, verify_ssl: bool
enumerate | Returns the number of devices associated with the account |
initialize | Initialize the API connection and authenticate the user credentials |
home | Stop (and go home) |
lock | Toggle device lock |
ots | Start One-Time-Schedule (OTS)| boundary: bool, runtime: str or int
pause | Pause mowing |
raindelay | Set new rain delay | rain_delay: str or int
restart | Reboot baseboard OS |
send | Send custom data to the API | data: str (JSON string!)
set_callback | If set, the module will call this function when data is received from the API | callback method
setzone | Set next zone to mow | zone: str or int
start | Start mowing routine |
toggle_partymode | Toggle party mode if supported by device |
toggle_schedule | Toggle schedule on or off |
update | Retrieve current status from API |
zonetraining | Start zonetraining |

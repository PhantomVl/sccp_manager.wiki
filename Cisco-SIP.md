This is a new experimental option.

This will allow you to create a configuration for CISCO SIP devices on the tftp server.
You will need to configure the following options:
    * Server Config -> Support SIP device -> Enabled 
    * System Parametrs -> SCCP Model Information -> Add model 
    * System Parametrs -> SIP Dial plan Information -> Add Dial plan
    * Create a new Sip device or use existing ones
    * Phones manager -> Sip Cisco Phone -> Add Device -> MAC SIP Devices
    * Phones manager -> Sip Cisco Phone -> Create CNF 
If everything is done correctly then Sip device will get persanal settings after device reboot/reload.
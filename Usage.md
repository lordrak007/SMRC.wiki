# Usage

1. Unpack downloaded package to any place you want.
2. 1. Run application with parameter "-gc". Application creates config.cfg which contains all possible opntions to change.
     - this won't work in forder with UAC (like Program Files) until app started with administrator privileges
2. 2. or crate file manually and paste example bellow.
3. Change COM port settings.
3. 1. In most cases change only COM port name and baud rate 
3. 2. When you change DeviceAutoSearch to true
3. 2. 1. then COM port settings are ignored
3. 2. 2. set up DeviceHeloMessage (not required)
3. 2. 3. set up DeviceEhloMessage (not required but wrong detection may occur)
3. 2. 4. Parity can not be changed and default is None
3. 2. 5. Also DataBits ca not be changed and default is 8

DeviceHeloMessage is used to start communication with desired device
DeviceEhloMessage is used to verify if is the device correct one

For example. SMRC Send "Hello". When Device recognize initial command then send back "Hello I am here".
Then SMRC start listening commands.

DeviceAutoSearchPrefferedBaudRates
 - it is used when SMRC negotiate connation. If you know your device using only 9600 baud rate then delete all other baud rates.
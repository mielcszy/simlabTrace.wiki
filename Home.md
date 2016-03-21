**simlabTrace** is a software (firmware) for the SIMtrace hardware (based on AT91SAM7).  
Please see http://bb.osmocom.org/trac/wiki/SIMtrace for more details about the SIMtrace.  
The firmware consists of two separate modules:
* **SIM Reader**  
Implements a CCID driver (USB Chip/Smart Card Interface Devices) to communicate with a SIM card inserted. It acts as a regular USB card reader.
* **SIM Forwarder**  
	Implements a CDC driver (USB Communication Device Class) to communicate with a mobile phone connected to the SIMtrace hardware using Flex-PCB cable.
	The communication between the SIMtrace and the mobile phone takes place on the USART/ISO7816 interface. 
	Data from the USART interface are forwarded via USB to the PC (both ways). A program called simLAB can handle such communication on the PC side and allows modification of APDU exchanged between a mobile phone (Mobile Equipment) and a SIM card. The SIM card should be connected using any external Smart Card Reader (should NOT be inserted into the SIMtrace slot).
	The simLAB application is responsible for routing the communication between the card reader and SIMtrace hardware (mobile phone).

	>> PICTURE <<
	
The project is a fork of Tom Schouten's (zwizwa) project (contains many bug fixes and improvements):    
https://github.com/zwizwa/at91work/tree/apdu_phone  
which in turn is based on OsmocomBB project:  
git://git.gnumonks.org/at91work.git  
git://git.osmocom.org/openpcd  

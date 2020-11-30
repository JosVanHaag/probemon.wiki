# Probemon

This script monitors probe requests sent from WiFi devices. 

It optionally writes them to stdout, to a logfile and/or sends the data to an MQTT broker.  
An ignore list with regular expressions can be used to ignore certain SSIDs, mac addresses, or requests above and below defined transmission strengths.

It is essentially based on the script from which it was forked, but is enhanced with some features and more robust for use with systemd.

The script was tested only on a Raspberry Pi 3b until now. Since it interacts with specific hardware, I can't say anything about how stable it runs on other systems. To use it, the WiFi adapter **must support monitor mode**. An updated guide for using a Raspberry Pi can be found here.

When the script is started, it checks if a monitoring device exists under the given name (default: mon0). If so, the monitor mode is activated. If not, the script itself will try to activate the monitor mode on wlan0. If this fails, the execution is aborted.

By checking and activating mon0 on the script side, it is no longer necessary to do this separately when using it as a system service.
Please keep in mind that monitoring probe requests can be an privacy issue. Be polite and make use of the ignore list to avoid gathering data you don't need anyway.


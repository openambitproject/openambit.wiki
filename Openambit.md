##Openambit 0.2

##Openambit 0.1
This is the first code "release" of the Openambit project. It contains a "driver" library and a bare GUI-application. The only goal with this release is to generate XML-files that can be compared to the XML-files Suunto's Moveslink produce.

Features/limitations:

* Read model, serial and firmware versios
* Read personal settings from device
* Read logs from device
* Store and read logs to/from internal XML-format (stored in ~/.openambit)
* Write logs to Moveslink-compatible XML-format (stored in ~/.openambit/movescount)
* Only support for Ambit2 devices

###Build instructions
Download the sourcecode and read the README file for building instructions.

###Syncronize your device

* Connect device to your Linux computer
* The device should be detected as a USB HID Device
* Make sure your user has read/write permissions to the related /dev/hidraw[n]
* Start up the Openambit application
* The right-hand device menu should now show the device model, serial and current charge
* Hit the "Sync now" button
* The application should now start the syncronisation, and a progress bar is shown
* That's it, there is not much more to do in the GUI in 0.1

###Compare sync result to Moveslink
Suunto's Moveslink application produces an XML-file for every log-entry. To be able to compare our sync result with Moveslink, Openambit also produces compatible XML-files.
Openambit's "Movescount XMLs" can be found in ~/.openambit/movescount.
Moveslinks XML-files can usually be found in C:\Users\<username>\AppData\Roaming\Suunto\Moveslink2.

A regular diff of those files produces a lot of differences, mainly because of floating point numbers rounding errors. Fortunately, a small Perl-script **movescountXmlDiff.pl** (distributed with the source code) can be used to get a more reasonable diff.

Go ahead, do your diffs, and when you find differences please add a new ticket to Sourceforge containing:

* Description of your exercise.
* Moveslinks XML file (from C:\Users\<username>\AppData\Roaming\Suunto\Moveslink2\)
* Openambit's "Movescount XML" (from ~/.openambit/movescount/)
* Openambit's internal storage XML (from ~/.openambit/)

##Openambit Development version
starting from mbernasocchi/openambit@837deaae435645b7ff76447c46c218035c1b5b83 in the misc folder you can find a udev rules file that allows fixing the The 'Failed to open device' error.
This is a permission issue as by default USB HID-devices get pretty restrictive permissions (at least in*buntu). 
To use the udev file simply do (on tested on ubuntu 13.10):

~~~~~~
    sudo cp 99-suunto-ambit.rules /lib/udev/rules.d/
    sudo udevadm control --reload
~~~~~~
If you don't want to use the udev rules file, check what hidraw-device number your watch got with dmesg, and make a sudo chmod 666 /dev/hidrawNN.
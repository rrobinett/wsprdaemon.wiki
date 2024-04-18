To make the frequency of the KiwiSDR more stable it is possible to insert an external frequency reference.
You can use a Bodnar or an RFZero or other external solutions.
There are some settings in the Admin interface / Config Tab that need to be done to make this work:

![image](https://github.com/rrobinett/wsprdaemon/assets/21102829/8b931718-c4fc-4f27-87f6-c658f461bc80)

The result can be seen on this page on the Admin interface / GPS Tab

![image](https://github.com/rrobinett/wsprdaemon/assets/21102829/29dcd850-80d7-489c-b049-74b6282f2d87)

The original 'best' external frequency setting was 66.66 MHz which has to do with the way the system is calculating and creating the derived frequencies.

Since KiwiSDR software version v1.649 the best setting is 66.672 MHz.

Source and status of this information : wpsrdaemon groups io message : By Gwyn G3ZIL · #2871 · Jan 4 -- status : confirmed

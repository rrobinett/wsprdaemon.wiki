
WD looks for the currently most active receiver.
Then it looks at the definition line for that receiver in WD.conf.
If WDS finds a bash remark on that definition line (i.e. the '#' character and all characters which follow it until the end of the line), 
 then WD searches for 'ANTENNA: ...' and if it finds it, the text after 'ANTENNA: ' is the description uploaded to PSKReporter.

For example 

declare RECEIVER_LIST=(
       "KA9Q_0                     wspr-pcm.local     AI6VN        CM88oi    NULL"     ### My main receiver.  ANTENNA: 75M E/W Beverage 
)

PSK Reporter would show the description '75M E/W Beverage'
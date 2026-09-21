The application can accept commands over HTTP in addition to accepting commands by Global Hot Keys.

Windows security limitations require an application be run as administrator to enable an HTTP listener on external IP addresses.  Windows security also disables Global Hot Keys when an application is run as administrator.  For that reason, the application only listens on localhost and 127.0.0.1.  To enable the HTTP listener, enter a port in the configuration and restart.  

To call a command, access the relevant url, such as http://127.0.0.1/api/AwayFieldgoal

Enabled commands are:
* AwayFieldgoal
* AwayPatKick
* AwayPatConversion
* AwayPossession
* AwaySafety
* AwayTouchdown
* AwayTimeoutAdd
* AwayTimeoutSubtract
* DownBlank
* DownOne
* DownTwo
* DownThree
* DownFour
* DownNext
* Flag
* HomeFieldgoal
* HomePatKick
* HomePatConversion
* HomePossession
* HomeSafety
* HomeTouchdown
* HomeTimeoutAdd
* HomeTimeoutSubtract
* PeriodOne
* PeriodTwo
* PeriodHalf
* PeriodThree
* PeriodFour
* PeriodOT
* PeriodFinal
* PeriodNext

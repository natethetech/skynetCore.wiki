References to [InitialState.com](www.initialstate.com)

***

# 2016-10-28 Graphing Stale Data
When the program dies or - worse - has a silently-unhandled internal exception, time continues whereas output to initialstate (and database) ceases. During this outage, line graphs will appear to "go blank". When output resumes, after a restart and/or bugfix, the graph will "jump" forward, with the data gaps filled with straight horizontal lines.
![Dead/Stale Data Causes Horizontal Straights](https://www.dropbox.com/s/9zwe4kpvtpx4a9e/2016-10-28_1318%20Graphing%20dead%20data.png?dl=1)

Implications:
* Do checks on output routines, ensuring not only that data is going out, but that data fits expected normals.
* Choose to flag-and-alert-on values outside expected normals rather than upload them
* Catch errors verbosely and carefully. Catch-alls keep daemons alive, but can cost you critical data if you're not paying attention
* Internet connectivity is almost as important as your program's stability. If your connection isn't perfect, make sure:
** You catch upload connection errors explicitly
** Mark the time your connection dies
** Either store your data in a matching data store behind your WAN connection and mark the timestamps when your WAN goes down and then back up - so you can track back and upload the missing data or,
** Implement a file buffer when the WAN goes down, and when the WAN comes back up, push the buffer up and clear it
** The ability to reset your router - relatively easy with a relay and a microcontroller - is priceless. Build yourself a WAN watchdog with a few parts and half an hour of coding!

***

# 2016-10-01 Uptime Graphing Shows Script Failure
Hardware and Daemon uptime data can be priceless! I display both uptime values as both graphs and last-value. Last Value is useful as a number - but graphing is where the real value lies. The shape of the line graph conveys a LOT of information, worthy of its own wiki page someday. For now, this is one of the most visible uses for an uptime graph - unexpected restarts!
![Script Failure Causes Line Graph to Drop Suddenly](https://www.dropbox.com/s/bbrewzu7mnsq2k1/2016-10-01_1549%20scriptFail.png?dl=1)

Implications:
* When the script starts right after dying, an abrupt 'drop' in the line graph to zero will be evident
* If the script takes some time to start up again, a forward-angled 'tooth' will be visible.
* If the script is 'flopping,' a sawtooth line will form. This needs its own wiki article, along with other implications/details

In FTC Blocks, timer commands are found in menu at the left side, under Utilities, Time, ElapsedTime.


<elapsed time object> ← new ElapsedTime
<br>Description: Create a new elapsed time object.

<elapsed time object> ← new ElapsedTime startTime call System.nanoTime
<br>Description: Create a new elapsed time object with seconds resolution and initialize it to the current system time or a value that you plug in in its place.

<elapsed time object> ← new ElapsedTime resolution
<br>Resolution [SECONDS or MILLISECONDS]
<br>Description: Create a new elapsed time object with the current system time with a resolution of SECONDS or MILLISECONDS.

<numeric value> ← ElapsedTime.StartTime timer <elapsedTime variable>
<br>Description: Return the start time of the specified elapsed time object using the current resolution of the elapsed time object.

<numeric value> ← ElapsedTime.Time timer <elapsedTime variable>
<br>Description: Return the elapsed time since the last reset of the specified elapsed time object in the resolution of the elapsed time object.

<numeric value> ← ElapsedTime.seconds timer <elapsedTime variable>
<br>Description: Return the elapsed time in seconds since the last reset of the elapsed time object.

<numeric value> ← ElapsedTime.Milliseconds timer <elapsedTime variable>
<br>Description: Return the elapsed time in milliseconds since the last rest of the elapsed time object.

<numeric value> ← ElapsedTime.Resolution timer <elapsedTime variable>
<br>Description: Return the current resolution of the elapsed time object – either SECONDS or MILLISECONDS.

call ElapsedTime.reset timer <elapsedTimeVariable>
<br>Description: Reset the specified elapsed time object.

call ElapsedTime.log timer <elapsedTimeVariable> label <text value>
<br>Description: Log a message indicating how long the elapsed time object has been running using the indicated <text value>,

<text value> ← call ElapsedTime.toText timer <elapsedTimeVariable>
<br>Description: Return a text string giving the elapsed time of the elapsed time object.

All implemented methods and fields in calendars:

<br/>

# Methods
Here

<table>

  <tr>
    <td><b>Method Signature</b></td>
    <td><b>Return Type</b></td>
  </tr>
  
  <tr>
    <td><b>• add</b> (int field, int amount)</td>
    <td>void</td>
  </tr>
  <tr>
    <td colspan="2"><i>Adds or subtracts the specified amount of time to the given calendar field, based on the calendar's rules.</i></td>
  </tr>
  
  <tr>
    <td><b>• after</b> (Object whenCalendar)</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns whether this Calendar represents a time after the time represented by the specified Object.</i></td>
  </tr>
  
  <tr>
    <td><b>• before</b> (Object whenCalendar)</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns whether this Calendar represents a time before the time represented by the specified Object.</i></td>
  </tr>
  
  <tr>
    <td><b>• clear</b> ()</td>
    <td>void</td>
  </tr>
  <tr>
    <td colspan="2"><i>Sets all the calendar field values and the time value (millisecond offset from the Epoch) of this Calendar undefined.</i></td>
  </tr>
  
  <tr>
    <td><b>• clear</b> (int field)</td>
    <td>void</td>
  </tr>
  <tr>
    <td colspan="2"><i>Sets the given calendar field value and the time value (millisecond offset from the Epoch) of this Calendar undefined.</i></td>
  </tr>
  
  <tr>
    <td><b>• clone</b> ()</td>
    <td>void</td>
  </tr>
  <tr>
    <td colspan="2"><i>Creates and returns a copy of this object.</i></td>
  </tr>
  
  <tr>
    <td><b>• compareTo</b> (PrimeCalendar anotherCalendar)</td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Compares the time values (millisecond offsets from the Epoch) represented by two PrimeCalendar objects.</i></td>
  </tr>
  
  <tr>
    <td><b>• equals</b> (Object object)</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td colspan="2"><i>Compares this Calendar to the specified Object.</i></td>
  </tr>
  
  <tr>
    <td><b>• get</b> (int field)</td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns the value of the given calendar field.</i></td>
  </tr>
  
  <tr>
    <td><b>• getActualMaximum</b> (int field)</td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns the maximum value that the specified calendar field could have, given the time value of this Calendar.</i></td>
  </tr>
  
  <tr>
    <td><b>• getActualMinimum</b> (int field)</td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns the minimum value that the specified calendar field could have, given the time value of this Calendar.</i></td>
  </tr>
  
  <tr>
    <td><b>• getDisplayName</b> (int field, int style, Locale locale)</td>
    <td>String</td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns the string representation of the calendar field value in the given style and locale.</i></td>
  </tr>
  
  <tr>
    <td><b>• getDisplayNames</b> (int field, int style, Locale locale)</td>
    <td>Map<String, Integer></td>
  </tr>
  <tr>
    <td colspan="2"><i>Returns a Map containing all names of the calendar field in the given style and locale and their corresponding field values.</i></td>
  </tr>
  
  <tr>
    <td><b>• getFirstDayOfWeek</b> ()</td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Gets what the first day of the week is; e.g., SUNDAY in the U.S., MONDAY in France.</i></td>
  </tr>
  
  <tr>
    <td><b>• getGreatestMinimum</b> (int field)</td>
    <td>int</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns the highest minimum value for the given calendar field of this Calendar instance.</i></td>
  </tr>
  
  <tr>
    <td><b>• getLeastMaximum</b> (int field)</td>
    <td>int</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns the lowest maximum value for the given calendar field of this Calendar instance.</i></td>
  </tr>
  
  <tr>
    <td><b>• getMaximum</b> (int field)</td>
    <td>int</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns the maximum value for the given calendar field of this Calendar instance.</i></td>
  </tr>
  
  <tr>
    <td><b>• getMinimum</b> (int field)</td>
    <td>int</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns the minimum value for the given calendar field of this Calendar instance.</i></td>
  </tr>
  
  <tr>
    <td><b>• getTime</b> ()</td>
    <td>Date</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns a Date object representing this Calendar's time value (millisecond offset from the Epoch").</i></td>
  </tr>
  
  <tr>
    <td><b>• getTimeInMillis</b> ()</td>
    <td>long</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns this Calendar's time value in milliseconds.</i></td>
  </tr>
  
  <tr>
    <td><b>• getTimeZone</b> ()</td>
    <td>TimeZone</td>
   </tr>
  <tr>
    <td colspan="2"><i>Gets the time zone.</i></td>
  </tr>
  
  <tr>
    <td><b>• hashCode</b> ()</td>
    <td>int</td>
   </tr>
  <tr>
    <td colspan="2"><i>Returns a hash code for this calendar.</i></td>
  </tr>
  
  <tr>
    <td><b>• isSet</b> (int field)</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td colspan="2"><i>Determines if the given calendar field has a value set, including cases that the value has been set by internal fields calculations triggered by a get method call.</i></td>
  </tr>
  
  <tr>
    <td><b>• roll</b> (int field, boolean up)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Adds or subtracts (up/down) a single unit of time on the given time field without changing larger fields.</i></td>
  </tr>  
  
  <tr>
    <td><b>• roll</b> (int field, int amount)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Adds the specified (signed) amount to the specified calendar field without changing larger fields.</i></td>
  </tr>  
  
  <tr>
    <td><b>• set</b> (int field, int value)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets the given calendar field to the given value.</i></td>
  </tr>  
  
  <tr>
    <td><b>• set</b> (int year, int month, int dayOfMonth)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets the values for the calendar fields YEAR, MONTH, and DAY_OF_MONTH.</i></td>
  </tr>  
  
  <tr>
    <td><b>• set</b> (int year, int month, int dayOfMonth, int hourOfDay, int minute)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets the values for the calendar fields YEAR, MONTH, DAY_OF_MONTH, HOUR_OF_DAY, and MINUTE.</i></td>
  </tr>  
  
  <tr>
    <td><b>• set</b> (int year, int month, int dayOfMonth, int hourOfDay, int minute, int second)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets the values for the fields YEAR, MONTH, DAY_OF_MONTH, HOUR, MINUTE, and SECOND.</i></td>
  </tr>  
  
  <tr>
    <td><b>• setFirstDayOfWeek</b> (int value)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets what the first day of the week is; e.g., SUNDAY in the U.S., MONDAY in France.</i></td>
  </tr>  
  
  <tr>
    <td><b>• setTime</b> (Date date)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets this Calendar's time with the given Date.</i></td>
  </tr>  
  
  <tr>
    <td><b>• setTimeInMillis</b> (long millis)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets this Calendar's current time from the given long value.</i></td>
  </tr>  
  
  <tr>
    <td><b>• setTimeZone</b> (TimeZone value)</td>
    <td>void</td>
   </tr>
  <tr>
    <td colspan="2"><i>Sets the time zone with the given time zone value.</i></td>
  </tr>  
  
  <tr>
    <td><b>• toString</b> ()</td>
    <td>String</td>
   </tr>
  <tr>
    <td colspan="2"><i>Return a string representation of this calendar.</i></td>
  </tr>  
  
</table>

<br/>

# Fields
Here

<table>

  <tr>
    <td><b>Field</b></td>
    <td><b>Type</b></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>ERA</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the era, e.g., AD or BC in the Julian calendar.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>YEAR</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the year.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>MONTH</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the month.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>WEEK_OF_YEAR</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the week number within the current year.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>WEEK_OF_MONTH</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the week number within the current month.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DATE</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the day of the month.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DAY_OF_MONTH</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the day of the month.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DAY_OF_YEAR</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the day number within the current year.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DAY_OF_WEEK</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the day of the week.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DAY_OF_WEEK_IN_MONTH</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the ordinal number of the day of the week within the current month.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>AM_PM</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating whether the HOUR is before or after noon.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>HOUR</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the hour of the morning or afternoon.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>HOUR_OF_DAY</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the hour of the day.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>MINUTE</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the minute within the hour.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>SECOND</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the second within the minute.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>MILLISECOND</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the millisecond within the second.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>ZONE_OFFSET</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the raw offset from GMT in milliseconds.</i></td>
  </tr>
  
  <tr>
    <td><b>• </b>Calendar.<b>DST_OFFSET</b></td>
    <td>int</td>
  </tr>
  <tr>
    <td colspan="2"><i>Field number for get and set indicating the daylight saving offset in milliseconds.</i></td>
  </tr>
  
</table>
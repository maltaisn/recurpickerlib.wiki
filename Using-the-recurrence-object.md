After a recurrence is selected with the recurrence dialog or the view, you get a [`Recurrence`](https://github.com/maltaisn/recurpickerlib/blob/master/recurpicker/src/main/java/com/maltaisn/recurpicker/Recurrence.java) object.

A few useful methods are provided with it:

- **`boolean equals(Object obj)`**: Test if a recurrence is equal to another. This compares every field and checks if start dates and end dates are on the same day (not same millis)
    - `obj`: recurrence to compare

- **`String format(@NonNull Context context, @NonNull DateFormat dateFormat)`**: Get a localized formatted summary of the recurrence, for example *`Repeats every week on Sun, Fri; for 5 events`*, *`Does not repeat`*, or *`Repeats every month on the same day of the month`*.
    - `context`: context used to get localized strings
    - `dateFormat`: date format to use for end dates in the summary

- **`boolean isRepeatedOnDayOfWeek(int day)`**: Check if the recurrence is repeated on a day of the week, if period is`WEEKLY`. You can also use `getDaySetting()` to get the bit field of all days, or the monthly option if period is `MONTHLY`.
    - `day`: any of `Calendar.SUNDAY` to `Calendar.SATURDAY`

- **`List<Long> findRecurrences(long from, int amount)`**: Get recurrence's of the recurrence.
    - `from`: date in milliseconds after which to get recurrence, set to -1 to get recurrences after starting date.
    - `amount`: maximum number of recurrences to get. There may be less depending on end type.
    - Returns an ArrayList of dates in milliseconds.

- **`List<Long> findRecurrencesBasedOn(long base, int baseRepeats, long fromDate, int amount)`**: Get recurrence's of the recurrence based on an already calculated recurrence. It is useful if you want to find the next recurrence when you already know one because it prevents useless iterations. Just make sure to use a correct recurrence as the base.
    - `base`: base recurrence date in milliseconds
    - `baseRepeats`: how many events had already happened when the base recurrence happened. If recurrence doesn't end after a number of events, you can set any value it doesn't matter.
    - `fromDate`: date in milliseconds after which to get recurrence, set to -1 to get any recurrence after base recurrence.
    - `amount`: maximum number of recurrences to get. There may be less depending on end type.
    - Returns an ArrayList of dates in milliseconds.

Here's an example of this last method:

```java
Recurrence r = new Recurrence(System.currentTimeMillis(), Recurrence.DAILY).setEndByCount(1000);
List<Long> first900 = findRecurrences(-1, 900);  // Get first 900 recurrences

// Get 1000 more recurrences based on last one computed. Because we set baseRepeats 
// to 900, the method will only find 100 more events and not 1000.
List<Long> last = findRecurrencesBasedOn(first900.get(first900.size()-1), 900, -1, 1000);
```

## Editing a recurrence
If you wish to edit a recurrence, take a look at [Creating or editing a recurrence](https://github.com/maltaisn/recurpickerlib/wiki/Creating-or-editing-a-recurrence).
The recurrence picker have several options to customize its appearance and behaviour. The same options can be applied on both the dialog and the view because both classes implements `RecurrencePickerSettings`. Each method returns the instance of the dialog or view so the methods can be chained like this: `picker.setRecurrence(r, date).setDateFormat(df1, df2).setMaxFrequency(70)`. Most methods should be called before showing the dialog, or the recurrence creator if using the picker view.

- **`setDateFormat(@NonNull DateFormat endDateFormat, @NonNull DateFormat optionListDateFormat)`**
    - `endDateFormat`: date format used for showing end date in the recurrence creator. This one is usually shorter ex: 01-01-2018.
    - `optionListDateFormat`: date format used for showing end date in the option list. (first screen) This one is usually longer ex: Sun Jan 01, 2018.

- **`setRecurrence(@Nullable Recurrence recurrence, long startDate)`**: Initialize picker with a recurrence
    - `recurrence`: recurrence to display, use null for the default "does not repeat".
    - `startDate`: starting date of recurrence to be returned, use 0 for current date.

- **`setMaxEventCount(int max)`**: Set the maximum number of events
    - `max`: Maximum event count that can be set. Set -1 for no maximum (actual no maximum is `RecurrencePickerView.MAX_FIELD_VALUE`, or 999999999) Default value is 999.

- **`setMaxFrequency(int max)`**: Set the maximum frequency
    - `max`: Maximum frequency that can be set. Set -1 for no maximum (actual no maximum is `RecurrencePickerView.MAX_FIELD_VALUE`, or 999999999) Default value is 99.

- **`setMaxEndDate(long time)`**
    - `time`: date in milliseconds, set to -1 for no maximum. Default is no maximum.

- **`setDefaultEndDate(boolean usePeriod, int interval)`**: Set the default end date
    - `usePeriod`: If true, will use the currently selected period as the unit of the interval ex: if repeating weekly and interval is 3, default end date will be 3 weeks after start date. If false, will use days as the unit of the interval. Default is true.
    - `interval`: How many periods/days after start date to set default end date. Default is 3.

- **`setDefaultEndCount(int count)`**: Set the number of events to show by default
    - `count`: Number of events to show by default. Default is 5 events.

- **`setSkipOptionList(boolean skip)`**: Set whether to skip the first screen, the list of default recurrence options, and only show the recurrence creator.
    - `skip`: Whether to skip it or not. Default is false.

- **`setShowDoneButtonInOptionList(boolean show)`**: Set whether to show the Done button in the first screen, the list of default recurrence options, or to hide it. If shown, listener won't be called when option is clicked, only when done button is.
    - `show`: Whether to show it or not. Default is false.

- **`setShowHeaderInOptionList(boolean show)`**: Set whether the header should be displayed in the first screen, the list of default recurrence options, or not. If you wish to also hide the header in the creator mode, you can change its background color.
    - `show`: Whether to show it or not. Default is true.

- **`setShowCancelButton(boolean show)`**: Set whether to show a cancel button or not. Cancel button is placed at the left side of the done button.
    - `show`: Whether to show it or not. Default is false.

## Screenshots
<img src="https://github.com/maltaisn/recurpickerlib/raw/master/screenshots/settings1.gif" alt="Monthly recurrence" width="500px"/>

<img src="https://github.com/maltaisn/recurpickerlib/raw/master/screenshots/settings2.gif" alt="Monthly recurrence" width="500px"/>
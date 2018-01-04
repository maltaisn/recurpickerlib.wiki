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

- **`setEnabledModes(boolean optionListEnabled, boolean creatorEnabled)`**: Select which modes are enabled: default options list and recurrence creator. At least one of them has to be.
    - `optionListEnabled`: Whether to enable the default options list. Default is true.
    - `creatorEnabled `: Whether to enable the recurrence creator. Default is true.

- **`setShowDoneButtonInOptionList(boolean show)`**: Set whether to show the Done button in the first screen, the list of default recurrence options, or to hide it. If shown, listener won't be called when option is clicked, only when done button is.
    - `show`: Whether to show it or not. Default is false.

- **`setShowHeaderInOptionList(boolean show)`**: Set whether the header should be displayed in the first screen, the list of default recurrence options, or not. If you wish to also hide the header in the creator mode, you can change its background color.
    - `show`: Whether to show it or not. Default is true.

- **`setShowCancelButton(boolean show)`**: Set whether to show a cancel button or not. Cancel button is placed at the left side of the done button.
    - `show`: Whether to show it or not. Default is false.

- **`setEnabledPeriods(int periods)`**: Set which periods are available to be used. Note that NONE period cannot be disabled. You must set at least one period.
    - `periods `: bit field of `1 << [Recurrence.DAILY to Recurrence.YEARLY]`.<br>Ex: `periods = (1 << Recurrence.DAILY) | (1 << Recurrence.WEEKLY)` (Don't forget the parentheses!)<br>Another way would be to use binary literal ex: `periods = 0b1111` (all periods)

- **`setEnabledEndTypes(int types)`**: Set which end types are available to be used. Note that `END_BY_DATE_OR_COUNT` is not implemented. You must set at least one type. If that's the case, end type spinner will be disabled. If the only end type set is forever, end type spinner completely disappears.
    - `types`: bit field of `1 << [Recurrence.END_NEVER, END_BY_DATE and END_BY_COUNT]`.<br>Ex: `periods = (1 << Recurrence.END_BY_DATE) | (1 << Recurrence.END_BY_COUNT)` (Don't forget the parentheses!)<br>Another way would be to use binary literal ex: `periods = 0b111` (all types)

## Screenshots
<img src="https://github.com/maltaisn/recurpickerlib/raw/master/screenshots/settings1.gif" alt="Monthly recurrence" width="500px"/>

<img src="https://github.com/maltaisn/recurpickerlib/raw/master/screenshots/settings2.gif" alt="Monthly recurrence" width="500px"/>

(The screenshots are from v1.0)
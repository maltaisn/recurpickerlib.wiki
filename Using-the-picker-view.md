The dialog is what most people choose to select a recurrence, but you might want to include the picker view directly in your interface, or use it in a dialog with other widgets. For this purpose, you can use the `RecurrencePickerView` by itself.

```xml
<com.maltaisn.recurpicker.RecurrencePickerView
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    />
```

The view has a few more settings than the dialog, you can set them with these methods:

- **`setOnRecurrenceSelectedListener(@Nullable OnRecurrenceSelectedListener listener)`**: Instead of the callback the dialog uses, the view uses a listener. The reason of this is that the dialog's caller activity might change during the dialog's lifetime, become the dialog instante in kept on configuration changes. Using a listener would be a memory leak.
    - `listener`: Listener to call when recurrence is selected and when cancel button is clicked. Set null to remove it. 

- **`setOnCreatorShownListener(@Nullable OnCreatorShownListener listener)`**
    - `listener`: Listener to call when picker view changes from option list to recurrence creator. This method may have limited use, but it is used by the dialog to briefly hide the dialog while its views and rearranged.

- **`getRecurrence()`**: Get the currently selected recurrence.

If you want to remove the header in the recurrence creator, look at the example in the [styling section](https://github.com/maltaisn/recurpickerlib/wiki/Styling-the-view).

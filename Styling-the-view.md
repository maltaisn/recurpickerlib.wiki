Many attributes are provided to style the view's colors and child views.

## Changing an attribute

You can change attribute in your app's `styles.xml`

```xml
<style name="AppTheme" parent="Theme.AppCompat.Light.NoActionBar">
    <item name="recurrencePickerStyle">@style/RecurrencePickerStyleCustom</item>
</style>

<!-- Recurrence picker theme -->
<style name="RecurrencePickerStyleCustom" parent="RecurrencePickerStyle">
    <!-- You can customize the recurrence picker style here -->
    <!-- This line remove the header's background -->
    <item name="colorHeaderBackground">@android:color/transparent</item>

    <!-- This line changes the option list check ImageView style -->
    <item name="optionCheckStyle">@style/OptionCheckStyleCustom</item>
</style>

<style name="OptionCheckStyleCustom" parent="OptionCheckStyle">
    <!-- Don't forget to specify the parent! -->
    <item name="android:src">@drawable/ic_custom_icon</item>
</style>
```

Parent style name is always the same as the attribute name, but starts with a capital letter. For example, attribute `freqSpinnerStyle` parent is `FreqSpinnerStyle`. It's important to specify the parent, because the parent style defines mandatory attributes like `layout_width`.

If you are declaring a `RecurrencePickerView` in a XML layout file, you can't use `style="..."`, you must set it in your app's `styles.xml`

## Available attributes
#### General attributes
- `colorPickerBackground`: background color of the picker
- `colorHeaderBackground`: background color of the header

#### Option list attributes
- `optionListTitleStyle`: option list header title TextView style
- `optionItemStyle`: option list item TextView style
- `optionItemSelectedColor`: option list item selected color
- `optionItemUnselectedColor`: option list item unselected color
- `optionCheckStyle`: option list item check ImageView style, parent is `OptionCheckStyle`

#### Recurrence creator attributes
- `labelTextAppearance`: text appearance used for all labels and EditTexts in the recurrence creator
- `freqSpinnerStyle`: style of the frequency spinner
- `freqSpinnerItemStyle`: style of a frequency spinner item
- `endSpinnerStyle`: style of the end type spinner
- `endSpinnerItemStyle`: style of an end type spinner item
- `weekButtonStyle`: style of a day of week ToggleButton. Its color can be customized with the other attributes below.
- `cancelButtonStyle`: style of the cancel button
- `doneButtonStyle`: style of the done button

#### Day of week buttons attributes
- `colorWeekButtonChecked`: color of the button's background when checked
- `colorWeekButtonUnchecked`: color of the button's background when unchecked
- `colorWeekButtonStroke`: color of the button's circle stroke
- `colorWeekButtonStrokeWidth`: width of the button's circle stroke
- `colorWeekButtonTextChecked`: color of the button's text when checked
- `colorWeekButtonTextUnchecked`:  color of the button's text when unchecked

There is no style attributes available for recurrence creator's individual labels and EditTexts, the switch and monthly settings radio buttons. If that could be useful for you, tell me, it isn't hard to add.
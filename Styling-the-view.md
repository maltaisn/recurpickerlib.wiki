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

Parent style name is similar to the attribute name, but starts with `Rp` (for Recurrence Picker) and a capital letter. For example, attribute `periodSpinnerStyle` parent is `RpPeriodSpinnerStyle`. It's important to specify the parent, because the parent style might define some attributes that you don't.

If you are declaring a `RecurrencePickerView` in a XML layout file, you **can't** use `style="..."`, you must set it in your app's `styles.xml`. (Actually `android:theme` might work, it's worth trying)

## Available attributes
#### General attributes
- `colorPickerBackground`: background color of the picker
- `colorHeaderBackground`: background color of the header

#### Option list attributes
- `optionListTitleStyle`: option list header title TextView style
- `optionItemStyle`: option list item TextView style
- `optionItemSelectedColor`: option list item selected color
- `optionItemUnselectedColor`: option list item unselected color
- `optionCheckStyle`: option list item check ImageView style
- `optionCheckSize`: option list item check width and height

#### Recurrence creator attributes
- `labelTextAppearance`: text appearance used for all labels and EditTexts in the recurrence creator
- `periodSpinnerStyle`: style of the period spinner
- `periodSpinnerItemStyle`: style of a period spinner selected item
- `periodSpinnerDropdownItemStyle`: style of a period spinner dropdown item
- `endSpinnerStyle`: style of the end type spinner
- `endSpinnerItemStyle`: style of a selected end type spinner selected item
- `endSpinnerDropdownItemStyle`: style of a end type spinner dropdown item
- `weekButtonStyle`: style of a day of week ToggleButton. Its color can be customized with the other attributes below.
- `cancelButtonStyle`: style of the cancel button
- `doneButtonStyle`: style of the done button

#### Day of week buttons attributes
- `colorWeekButtonChecked`: color of the button's background when checked
- `colorWeekButtonUnchecked`: color of the button's background when unchecked
- `colorWeekButtonStroke`: color of the button's circle stroke
- `colorWeekButtonStrokeWidth`: width of the button's circle stroke
- `colorWeekButtonTextChecked`: color of the button's text when checked
- `colorWeekButtonTextUnchecked`: color of the button's text when unchecked
- `weekButtonSize`: button width and height

#### String arrays attributes
- `periodSpinnerItemsText`: strings to use for period spinner items
- `endSpinnerItemsText`: strings to use for end type spinner items in dropdown
- `endSpinnerItemsTextAbbr`: strings to use for end type spinner items when selected (should be shorter)
- `weekButtonsText`: strings to use for day of week buttons text
- `optionListNoneText`: string to use for "Does not repeat" item in default options list
- `optionListCustomText`: string to use for "Custom..." item in default options list

There is no style attributes available for recurrence creator's individual labels and EditTexts, the switch and monthly settings radio buttons. If that could be useful for you, tell me, it isn't hard to add.
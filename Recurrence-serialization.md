In order to save the recurrence in a bundle or store the recurrence to permanent storage, you have three choices:

1. `Recurrence` is Parcelable and can be written to a Bundle.

2. [**`RRuleFormat`**](https://maltaisn.github.io/recurpickerlib/lib/com.maltaisn.recurpicker.format/-r-rule-formatter/index.html):
    This is the recommended way of storing recurrences to permanent storage. This class will encode a `Recurrence` object to a [RFC 5545](https://tools.ietf.org/html/rfc5545#section-3.3.10)-compliant string that looks like this: `RRULE:FREQ=WEEKLY;INTERVAL=10;BYDAY=SU,MO,TU,WE,TH,FR,SA`.
    - Encoding: `RRuleFormatter().format(Recurrence): String`.
    - Decoding: `RRuleFormatter().parse(String): Recurrence`.
    
3. [~~**`RecurrenceSerializer`**~~](https://maltaisn.github.io/recurpickerlib/lib/com.maltaisn.recurpicker.format/-r-rule-formatter/index.html): Encodes recurrences to a byte array. `RRuleFormat` is preferred.
    - Encoding: `RecurrenceSerializer().write(Recurrence): ByteArray`.
    - Decoding: `RecurrenceSerializer().read(ByteArray): Recurrence`.
    
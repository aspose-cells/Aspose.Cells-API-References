---
title: "DateTime Class"
linktitle: "DateTime"
articleTitle: "DateTime"
second_title: "Aspose.Cells for Python via Java API Reference"
description: "asposecells.api.DateTime class. Represents an instant in time, typically expressed as a date and time of day."
type: docs
weight: 1790
url: "/python-java/asposecells.api/datetime/"
keywords: "DateTime, asposecells.api, Aspose.Cells for Python via Java, Aspose.Cells API Reference"
product_version: "26.11"
---
## DateTime class

Represents an instant in time, typically expressed as a date and time of day.

```python
class DateTime
```

## Constructors

| Name | Description |
| --- | --- |
| [DateTime](#constructor)() | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_1)(int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_2)(int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_3)(int, int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_4)(int, int, int, int, int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_5)(int, int, int, int, int, int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_6)(int, int, int, int, int, int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_7)(int, int, int, int, int, int, int, int) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_8)(Date) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_9)(Calendar) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_10)(Date, bool) | Initializes a new instance of the DateTime class. |
| [DateTime](#constructor_11)(Calendar, bool) | Initializes a new instance of the DateTime class. |

## Methods

| Name | Description |
| --- | --- |
| [addDays](#adddays)(float) | Adds the specified number of days to the value of this instance. |
| [addHours](#addhours)(float) | Adds the specified number of hours to the value of this instance. |
| [addMilliseconds](#addmilliseconds)(float) | Adds the specified number of milliseconds to the value of this instance. |
| [addMinutes](#addminutes)(float) | Adds the specified number of minutes to the value of this instance. |
| [addMonths](#addmonths)(int) | Adds the specified number of months to the value of this instance. |
| [addSeconds](#addseconds)(float) | Adds the specified number of seconds to the value of this instance. |
| [addYears](#addyears)(int) | Adds the specified number of years to the value of this instance. |
| [compareTo](#compareto)(Any) | Compares the value of this instance to a specified object that contains a specified DateTime value, and returns an integer that indicates whether this instance is earlier than, the same as, or later than the specified DateTime value. |
| [compareTo](#compareto_1)(DateTime) | Compares the value of this instance to a specified DateTime value and returns an integer that indicates whether this instance is earlier than, the same as, or later than the specified DateTime value. |
| [equals](#equals)(Any) | Returns a value indicating whether this instance is equal to a specified object. |
| [getDay](#getday)() | Gets the day of the month represented by this instance. |
| [getDayOfWeek](#getdayofweek)() | Gets the day of the week represented by this instance. |
| [getDayOfYear](#getdayofyear)() | Gets the day of the year represented by this instance. |
| [getHour](#gethour)() | Gets the hour component of the date represented by this instance. |
| [getMillisecond](#getmillisecond)() | Gets the milliseconds component of the date represented by this instance. |
| [getMinute](#getminute)() | Gets the minute component of the date represented by this instance. |
| [getMonth](#getmonth)() | Gets the month component of the date represented by this instance. |
| [getNow](#getnow)() | Gets a DateTime object that is set to the current date and time on this computer, expressed as the local time. |
| [getSecond](#getsecond)() | Gets the seconds component of the date represented by this instance. |
| [getYear](#getyear)() | Gets the year component of the date represented by this instance. |
| [hashCode](#hashcode)() | Returns the hash code for this instance. |
| [toCalendar](#tocalendar)() | Converts the value of the current DateTime object to Calendar object. |
| [toDate](#todate)() | Converts the value of the current DateTime object to Date object. |
| [toLocalTime](#tolocaltime)() | Converts the value of the current DateTime object to local time. |
| [toString](#tostring)() | Converts the value of the current DateTime object to its equivalent string representation. |
| [toUniversalTime](#touniversaltime)() | Converts the value of the current DateTime object to Coordinated Universal Time(UTC). |

### DateTime() {#constructor}

Initializes a new instance of the DateTime class.

### DateTime(int) {#constructor_1}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### DateTime(int, int) {#constructor_2}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |

### DateTime(int, int, int) {#constructor_3}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |

### DateTime(int, int, int, int, int, int) {#constructor_4}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |
| value4 | int |  |
| value5 | int |  |
| value6 | int |  |

### DateTime(int, int, int, int, int, int, int) {#constructor_5}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |
| value4 | int |  |
| value5 | int |  |
| value6 | int |  |
| value7 | int |  |

### DateTime(int, int, int, int, int, int, int) {#constructor_6}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |
| value4 | int |  |
| value5 | int |  |
| value6 | int |  |
| value7 | int |  |

### DateTime(int, int, int, int, int, int, int, int) {#constructor_7}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |
| value2 | int |  |
| value3 | int |  |
| value4 | int |  |
| value5 | int |  |
| value6 | int |  |
| value7 | int |  |
| value8 | int |  |

### DateTime(Date) {#constructor_8}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| date | Date |  |

### DateTime(Calendar) {#constructor_9}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| calendar | Calendar |  |

### DateTime(Date, bool) {#constructor_10}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| date | Date |  |
| value | bool |  |

### DateTime(Calendar, bool) {#constructor_11}

Initializes a new instance of the DateTime class.

| Parameter | Type | Description |
| --- | --- | --- |
| calendar | Calendar |  |
| value | bool |  |

### addDays(float) {#adddays}

Adds the specified number of days to the value of this instance.

```python
def addDays(self, value : float) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A number of whole and fractional days. The value parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of days represented by value.

### addHours(float) {#addhours}

Adds the specified number of hours to the value of this instance.

```python
def addHours(self, value : float) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A number of whole and fractional hours. The value parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of hours represented by value.

### addMilliseconds(float) {#addmilliseconds}

Adds the specified number of milliseconds to the value of this instance.

```python
def addMilliseconds(self, value : float) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A number of whole and fractional milliseconds. The value parameter can be negative or positive. Note that this value is rounded to the nearest integer. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of milliseconds represented by value.

### addMinutes(float) {#addminutes}

Adds the specified number of minutes to the value of this instance.

```python
def addMinutes(self, value : float) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A number of whole and fractional minutes. The value parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of minutes represented by value.

### addMonths(int) {#addmonths}

Adds the specified number of months to the value of this instance.

```python
def addMonths(self, months : int) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| months | int | A number of months. The months parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and months.

### addSeconds(float) {#addseconds}

Adds the specified number of seconds to the value of this instance.

```python
def addSeconds(self, value : float) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | A number of whole and fractional seconds. The value parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of seconds represented by value.

### addYears(int) {#addyears}

Adds the specified number of years to the value of this instance.

```python
def addYears(self, value : int) -> DateTime
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | A number of years. The value parameter can be negative or positive. |

**Returns:** A DateTime object whose value is the sum of the date and time represented by this instance and the number of years represented by value.

### compareTo(Any) {#compareto}

Compares the value of this instance to a specified object that contains a specified DateTime value, and returns an integer that indicates whether this instance is earlier than, the same as, or later than the specified DateTime value.

```python
def compareTo(self, value : Any) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any | A boxed DateTime object to compare, or null. |

**Returns:** A signed number indicating the relative values of this instance and value. Value Description Less than zero This instance is earlier than value. Zero This instance is the same as value. Greater than zero This instance is later than value, or value is null.

### compareTo(DateTime) {#compareto_1}

Compares the value of this instance to a specified DateTime value and returns an integer that indicates whether this instance is earlier than, the same as, or later than the specified DateTime value.

```python
def compareTo(self, value : DateTime) -> int
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DateTime | A DateTime object to compare. |

**Returns:** A signed number indicating the relative values of this instance and the value parameter. Value Description Less than zero This instance is earlier than value. Zero This instance is the same as value. Greater than zero This instance is later than value.

### equals(Any) {#equals}

Returns a value indicating whether this instance is equal to a specified object.

```python
def equals(self, value : Any) -> bool
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Any | An object to compare to this instance. |

**Returns:** true if value is an instance of DateTime and equals the value of this instance; otherwise, false.

### getDay() {#getday}

Gets the day of the month represented by this instance.

```python
def getDay(self) -> int
```

**Returns:** int

### getDayOfWeek() {#getdayofweek}

Gets the day of the week represented by this instance.

```python
def getDayOfWeek(self) -> int
```

**Returns:** int

### getDayOfYear() {#getdayofyear}

Gets the day of the year represented by this instance.

```python
def getDayOfYear(self) -> int
```

**Returns:** int

### getHour() {#gethour}

Gets the hour component of the date represented by this instance.

```python
def getHour(self) -> int
```

**Returns:** int

### getMillisecond() {#getmillisecond}

Gets the milliseconds component of the date represented by this instance.

```python
def getMillisecond(self) -> int
```

**Returns:** int

### getMinute() {#getminute}

Gets the minute component of the date represented by this instance.

```python
def getMinute(self) -> int
```

**Returns:** int

### getMonth() {#getmonth}

Gets the month component of the date represented by this instance.

```python
def getMonth(self) -> int
```

**Returns:** int

### getNow() {#getnow}

Gets a DateTime object that is set to the current date and time on this computer, expressed as the local time.

```python
def getNow(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### getSecond() {#getsecond}

Gets the seconds component of the date represented by this instance.

```python
def getSecond(self) -> int
```

**Returns:** int

### getYear() {#getyear}

Gets the year component of the date represented by this instance.

```python
def getYear(self) -> int
```

**Returns:** int

### hashCode() {#hashcode}

Returns the hash code for this instance.

```python
def hashCode(self) -> int
```

**Returns:** int

### toCalendar() {#tocalendar}

Converts the value of the current DateTime object to Calendar object.

```python
def toCalendar(self) -> Calendar
```

**Returns:** Calendar

### toDate() {#todate}

Converts the value of the current DateTime object to Date object.

```python
def toDate(self) -> Date
```

**Returns:** [Date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html)

### toLocalTime() {#tolocaltime}

Converts the value of the current DateTime object to local time.

```python
def toLocalTime(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### toString() {#tostring}

Converts the value of the current DateTime object to its equivalent string representation.

```python
def toString(self) -> str
```

**Returns:** str

### toUniversalTime() {#touniversaltime}

Converts the value of the current DateTime object to Coordinated Universal Time(UTC).

```python
def toUniversalTime(self) -> DateTime
```

**Returns:** [DateTime](../../../asposecells.api/datetime/)

### See Also

* namespace [asposecells.api](../../asposecells.api/)
* assembly [Aspose.Cells](../../)


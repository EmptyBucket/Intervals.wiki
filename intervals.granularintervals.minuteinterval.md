[`< Back`](./)

---

# MinuteInterval

Namespace: Intervals.GranularIntervals

Represents an minute interval instance where the granule size is equal to a minute

```csharp
public class MinuteInterval : TimeGranularInterval, System.IComparable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.GranularInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.TimeGranularInterval, Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.MinuteInterval, Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1) → [GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1) → [TimeGranularInterval](./intervals.granularintervals.timegranularinterval) → [MinuteInterval](./intervals.granularintervals.minuteinterval)<br>
Implements [IComparable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1), [IEquatable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;TimeGranularInterval&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;MinuteInterval&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

## Properties

### **Year**

Year

```csharp
public int Year { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Month**

Month

```csharp
public int Month { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Day**

Day

```csharp
public int Day { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Hour**

Hour

```csharp
public int Hour { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Minute**

Minute

```csharp
public int Minute { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **LeftValue**

Left value of the interval

```csharp
public DateTime LeftValue { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **RightValue**

Right value of the interval

```csharp
public DateTime RightValue { get; set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

### **Inclusion**

Inclusion of the interval

```csharp
public IntervalInclusion Inclusion { get; set; }
```

#### Property Value

[IntervalInclusion](./intervals.intervals.intervalinclusion)<br>

### **Left**

Left endpoint of the interval

```csharp
public Endpoint<DateTime> Left { get; }
```

#### Property Value

[Endpoint&lt;DateTime&gt;](./intervals.points.endpoint-1)<br>

### **Right**

Right endpoint of the interval

```csharp
public Endpoint<DateTime> Right { get; }
```

#### Property Value

[Endpoint&lt;DateTime&gt;](./intervals.points.endpoint-1)<br>

## Constructors

### **MinuteInterval(Int32, Int32, Int32, Int32, Int32, DateTimeKind)**

Initializes a new instance of the [HourInterval](./intervals.granularintervals.hourinterval)
 with specified , , ,
 ,  and

```csharp
public MinuteInterval(int year, int month, int day, int hour, int minute, DateTimeKind kind)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`hour` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`minute` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`kind` [DateTimeKind](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind)<br>

## Methods

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **PrintMembers(StringBuilder)**

```csharp
protected bool PrintMembers(StringBuilder builder)
```

#### Parameters

`builder` [StringBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(TimeGranularInterval)**

```csharp
public bool Equals(TimeGranularInterval other)
```

#### Parameters

`other` [TimeGranularInterval](./intervals.granularintervals.timegranularinterval)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(MinuteInterval)**

```csharp
public bool Equals(MinuteInterval other)
```

#### Parameters

`other` [MinuteInterval](./intervals.granularintervals.minuteinterval)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Interval<DateTime> <Clone>$()
```

#### Returns

[Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

---

[`< Back`](./)

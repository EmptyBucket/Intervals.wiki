[`< Back`](./)

---

# PartOfTimeGranularInterval

Namespace: Intervals.GranularIntervals

Represents an part of the granular interval instance where the granule size is explicitly specified.
 That is, the granule size on the basis of which operations are executed can be larger or smaller than the interval itself

```csharp
public class PartOfTimeGranularInterval : TimeGranularInterval, System.IComparable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.GranularInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.TimeGranularInterval, Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.PartOfTimeGranularInterval, Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1) → [GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1) → [TimeGranularInterval](./intervals.granularintervals.timegranularinterval) → [PartOfTimeGranularInterval](./intervals.granularintervals.partoftimegranularinterval)<br>
Implements [IComparable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1), [IEquatable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;TimeGranularInterval&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;PartOfTimeGranularInterval&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

## Properties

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

### **PartOfTimeGranularInterval(Point&lt;DateTime&gt;, Point&lt;DateTime&gt;, TimeSpan)**

Initializes a new instance of the [PartOfTimeGranularInterval](./intervals.granularintervals.partoftimegranularinterval)
 with specified  and

```csharp
public PartOfTimeGranularInterval(Point<DateTime> leftPoint, Point<DateTime> rightPoint, TimeSpan granuleSize)
```

#### Parameters

`leftPoint` [Point&lt;DateTime&gt;](./intervals.points.point-1)<br>

`rightPoint` [Point&lt;DateTime&gt;](./intervals.points.point-1)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

### **PartOfTimeGranularInterval(DateTime, DateTime, TimeSpan, IntervalInclusion)**

Initializes a new instance of the [PartOfTimeGranularInterval](./intervals.granularintervals.partoftimegranularinterval)
 with specified ,  and

```csharp
public PartOfTimeGranularInterval(DateTime leftValue, DateTime rightValue, TimeSpan granuleSize, IntervalInclusion inclusion)
```

#### Parameters

`leftValue` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`rightValue` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

`inclusion` [IntervalInclusion](./intervals.intervals.intervalinclusion)<br>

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

### **Equals(PartOfTimeGranularInterval)**

```csharp
public bool Equals(PartOfTimeGranularInterval other)
```

#### Parameters

`other` [PartOfTimeGranularInterval](./intervals.granularintervals.partoftimegranularinterval)<br>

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

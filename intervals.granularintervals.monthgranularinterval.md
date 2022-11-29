[`< Back`](./)

---

# MonthGranularInterval

Namespace: Intervals.GranularIntervals

Represents an granular interval instance where the granule size is determined by the number of months in the interval

```csharp
public class MonthGranularInterval : GranularInterval`1, System.IComparable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.Intervals.Interval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.GranularInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.GranularIntervals.MonthGranularInterval, Intervals, Version=1.4.1.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1) → [GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1) → [MonthGranularInterval](./intervals.granularintervals.monthgranularinterval)<br>
Implements [IComparable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1), [IEquatable&lt;Interval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;MonthGranularInterval&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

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

### **MonthGranularInterval(Point&lt;DateTime&gt;, Point&lt;DateTime&gt;)**

Initializes a new instance of the [MonthGranularInterval](./intervals.granularintervals.monthgranularinterval)
 with specified  and

```csharp
public MonthGranularInterval(Point<DateTime> leftPoint, Point<DateTime> rightPoint)
```

#### Parameters

`leftPoint` [Point&lt;DateTime&gt;](./intervals.points.point-1)<br>

`rightPoint` [Point&lt;DateTime&gt;](./intervals.points.point-1)<br>

### **MonthGranularInterval(DateTime, DateTime, IntervalInclusion)**

Initializes a new instance of the [MonthGranularInterval](./intervals.granularintervals.monthgranularinterval)
 with specified ,  and

```csharp
public MonthGranularInterval(DateTime leftValue, DateTime rightValue, IntervalInclusion inclusion)
```

#### Parameters

`leftValue` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`rightValue` [DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

`inclusion` [IntervalInclusion](./intervals.intervals.intervalinclusion)<br>

## Methods

### **Move(Int32)**

Returns a new interval moved by the specified .
 If the  is positive, then move to the right, if negative, then move to the left

```csharp
public GranularInterval<DateTime> Move(int granulesCount)
```

#### Parameters

`granulesCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **ExpandLeft(Int32)**

Returns a new interval expanded by the specified  to the right

```csharp
public GranularInterval<DateTime> ExpandLeft(int granulesCount)
```

#### Parameters

`granulesCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **ExpandRight(Int32)**

Returns a new interval expanded by the specified  to the left

```csharp
public GranularInterval<DateTime> ExpandRight(int granulesCount)
```

#### Parameters

`granulesCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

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

### **Equals(GranularInterval&lt;DateTime&gt;)**

```csharp
public bool Equals(GranularInterval<DateTime> other)
```

#### Parameters

`other` [GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(MonthGranularInterval)**

```csharp
public bool Equals(MonthGranularInterval other)
```

#### Parameters

`other` [MonthGranularInterval](./intervals.granularintervals.monthgranularinterval)<br>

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

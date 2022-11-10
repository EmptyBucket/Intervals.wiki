[`< Back`](./)

---

# SecondInterval

Namespace: Intervals.GranularIntervals

Represents an second interval instance where the granule size is equal to a second

```csharp
public class SecondInterval : TimeGranularInterval, Intervals.Intervals.IInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], System.IComparable`1[[Intervals.Intervals.IInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.3.1.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[Intervals.Intervals.IInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.3.1.0, Culture=neutral, PublicKeyToken=null]], System.Collections.Generic.IEnumerable`1[[Intervals.Intervals.IInterval`1[[System.DateTime, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], Intervals, Version=1.3.1.0, Culture=neutral, PublicKeyToken=null]], System.Collections.IEnumerable, IGranularInterval`1
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1) → [TimeGranularInterval](./intervals.granularintervals.timegranularinterval) → [SecondInterval](./intervals.granularintervals.secondinterval)<br>
Implements [IInterval&lt;DateTime&gt;](./intervals.intervals.iinterval-1), [IComparable&lt;IInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1), [IEquatable&lt;IInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEnumerable&lt;IInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1), [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable), [IGranularInterval&lt;DateTime&gt;](./intervals.granularintervals.igranularinterval-1)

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

### **Second**

Second

```csharp
public int Second { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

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

### **Inclusion**

Inclusion of the interval

```csharp
public IntervalInclusion Inclusion { get; }
```

#### Property Value

[IntervalInclusion](./intervals.intervals.intervalinclusion)<br>

## Constructors

### **SecondInterval(Int32, Int32, Int32, Int32, Int32, Int32, DateTimeKind)**

Initializes a new instance of the [SecondInterval](./intervals.granularintervals.secondinterval)
 with specified , , ,
 , ,  and

```csharp
public SecondInterval(int year, int month, int day, int hour, int minute, int second, DateTimeKind kind)
```

#### Parameters

`year` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`month` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`day` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`hour` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`minute` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`second` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

`kind` [DateTimeKind](https://docs.microsoft.com/en-us/dotnet/api/system.datetimekind)<br>

---

[`< Back`](./)

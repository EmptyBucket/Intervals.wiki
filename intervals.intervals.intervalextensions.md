[`< Back`](./)

---

# IntervalExtensions

Namespace: Intervals.Intervals

```csharp
public static class IntervalExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [IntervalExtensions](./intervals.intervals.intervalextensions)

## Methods

### **Ceiling(Interval&lt;DateTime&gt;, TimeSpan)**

Returns the smallest interval aligned to  that is greater than or equal to the specified

```csharp
public static GranularInterval<DateTime> Ceiling(Interval<DateTime> interval, TimeSpan granuleSize)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **CeilingToMonth(Interval&lt;DateTime&gt;)**

Returns the smallest interval aligned to month that is greater than or equal to the specified

```csharp
public static GranularInterval<DateTime> CeilingToMonth(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **CeilingToQuarter(Interval&lt;DateTime&gt;)**

Returns the smallest interval aligned to quarter that is greater than or equal to the specified

```csharp
public static GranularInterval<DateTime> CeilingToQuarter(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **CeilingToHalfYear(Interval&lt;DateTime&gt;)**

Returns the smallest interval aligned to half-year that is greater than or equal to the specified

```csharp
public static GranularInterval<DateTime> CeilingToHalfYear(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **CeilingToYear(Interval&lt;DateTime&gt;)**

Returns the smallest interval aligned to year that is greater than or equal to the specified

```csharp
public static GranularInterval<DateTime> CeilingToYear(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **Combine&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the union of the specified  intervals

```csharp
public static IEnumerable<Interval<T>> Combine<T>(IEnumerable<Interval<T>> enumerable)
```

#### Type Parameters

`T`<br>

#### Parameters

`enumerable` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Combine&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the union of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Combine<T>(IEnumerable<Interval<T>> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Combine&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns the union of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Combine<T>(IEnumerable<Interval<T>> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Combine&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the union of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Combine<T>(Interval<T> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Combine&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns the union of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Combine<T>(Interval<T> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Floor(Interval&lt;DateTime&gt;, TimeSpan)**

Returns the largest interval aligned to  that is less than or equal to the specified

```csharp
public static GranularInterval<DateTime> Floor(Interval<DateTime> interval, TimeSpan granuleSize)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **FloorToMonth(Interval&lt;DateTime&gt;)**

Returns the largest interval aligned to month that is less than or equal to the specified

```csharp
public static GranularInterval<DateTime> FloorToMonth(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **FloorToQuarter(Interval&lt;DateTime&gt;)**

Returns the largest interval aligned to quarter that is less than or equal to the specified

```csharp
public static GranularInterval<DateTime> FloorToQuarter(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **FloorToHalfYear(Interval&lt;DateTime&gt;)**

Returns the largest interval aligned to half-year that is less than or equal to the specified

```csharp
public static GranularInterval<DateTime> FloorToHalfYear(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **FloorToYear(Interval&lt;DateTime&gt;)**

Returns the largest interval aligned to year that is less than or equal to the specified

```csharp
public static GranularInterval<DateTime> FloorToYear(Interval<DateTime> interval)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **IsInclude&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns true if the specified  intervals include  intervals, otherwise returns false

```csharp
public static bool IsInclude<T>(IEnumerable<Interval<T>> outer, IEnumerable<Interval<T>> inner)
```

#### Type Parameters

`T`<br>

#### Parameters

`outer` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`inner` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsInclude&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns true if the specified  intervals include  intervals, otherwise returns false

```csharp
public static bool IsInclude<T>(IEnumerable<Interval<T>> outer, Interval<T> inner)
```

#### Type Parameters

`T`<br>

#### Parameters

`outer` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`inner` Interval&lt;T&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsInclude&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns true if the specified  intervals include  intervals, otherwise returns false

```csharp
public static bool IsInclude<T>(Interval<T> outer, IEnumerable<Interval<T>> inner)
```

#### Type Parameters

`T`<br>

#### Parameters

`outer` Interval&lt;T&gt;<br>

`inner` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsInclude&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns true if the specified  intervals include  intervals, otherwise returns false

```csharp
public static bool IsInclude<T>(Interval<T> outer, Interval<T> inner)
```

#### Type Parameters

`T`<br>

#### Parameters

`outer` Interval&lt;T&gt;<br>

`inner` Interval&lt;T&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsOverlap&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns true if the specified  and  intervals intersect, otherwise returns false

```csharp
public static bool IsOverlap<T>(IEnumerable<Interval<T>> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsOverlap&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns true if the specified  and  intervals intersect, otherwise returns false

```csharp
public static bool IsOverlap<T>(IEnumerable<Interval<T>> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsOverlap&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns true if the specified  and  intervals intersect, otherwise returns false

```csharp
public static bool IsOverlap<T>(Interval<T> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsOverlap&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns true if the specified  and  intervals intersect, otherwise returns false

```csharp
public static bool IsOverlap<T>(Interval<T> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Overlap&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the intersection of the specified  intervals

```csharp
public static IEnumerable<Interval<T>> Overlap<T>(IEnumerable<Interval<T>> enumerable)
```

#### Type Parameters

`T`<br>

#### Parameters

`enumerable` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Overlap&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the intersection of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Overlap<T>(IEnumerable<Interval<T>> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Overlap&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns the intersection of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Overlap<T>(IEnumerable<Interval<T>> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Overlap&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the intersection of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Overlap<T>(Interval<T> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Overlap&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns the intersection of the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Overlap<T>(Interval<T> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Round(Interval&lt;DateTime&gt;, TimeSpan, MidpointRounding)**

Rounds a  to a interval aligned to , and uses the specified rounding convention for midpoint values.

```csharp
public static GranularInterval<DateTime> Round(Interval<DateTime> interval, TimeSpan granuleSize, MidpointRounding midpointRounding)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

`midpointRounding` [MidpointRounding](https://docs.microsoft.com/en-us/dotnet/api/system.midpointrounding)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **RoundToMonth(Interval&lt;DateTime&gt;, MidpointRounding)**

Rounds a  to a interval aligned to month, and uses the specified rounding convention for midpoint values.

```csharp
public static GranularInterval<DateTime> RoundToMonth(Interval<DateTime> interval, MidpointRounding midpointRounding)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`midpointRounding` [MidpointRounding](https://docs.microsoft.com/en-us/dotnet/api/system.midpointrounding)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **RoundToQuarter(Interval&lt;DateTime&gt;, MidpointRounding)**

Rounds a  to a interval aligned to quarter, and uses the specified rounding convention for midpoint values.

```csharp
public static GranularInterval<DateTime> RoundToQuarter(Interval<DateTime> interval, MidpointRounding midpointRounding)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`midpointRounding` [MidpointRounding](https://docs.microsoft.com/en-us/dotnet/api/system.midpointrounding)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **RoundToHalfYear(Interval&lt;DateTime&gt;, MidpointRounding)**

Rounds a  to a interval aligned to half-year, and uses the specified rounding convention for midpoint values.

```csharp
public static GranularInterval<DateTime> RoundToHalfYear(Interval<DateTime> interval, MidpointRounding midpointRounding)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`midpointRounding` [MidpointRounding](https://docs.microsoft.com/en-us/dotnet/api/system.midpointrounding)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **RoundToYear(Interval&lt;DateTime&gt;, MidpointRounding)**

Rounds a  to a interval aligned to year, and uses the specified rounding convention for midpoint values.

```csharp
public static GranularInterval<DateTime> RoundToYear(Interval<DateTime> interval, MidpointRounding midpointRounding)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`midpointRounding` [MidpointRounding](https://docs.microsoft.com/en-us/dotnet/api/system.midpointrounding)<br>

#### Returns

[GranularInterval&lt;DateTime&gt;](./intervals.granularintervals.granularinterval-1)<br>

### **Split(Interval&lt;DateTime&gt;, TimeSpan)**

Splits the interval into sub-intervals of  length and
 the rest, which was less than  in length

```csharp
public static IEnumerable<GranularInterval<DateTime>> Split(Interval<DateTime> interval, TimeSpan granuleSize)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`granuleSize` [TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/system.timespan)<br>

#### Returns

[IEnumerable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **SplitByMonths(Interval&lt;DateTime&gt;, Int32)**

Splits the interval into sub-intervals of  length and
 the rest, which was less than  in length

```csharp
public static IEnumerable<GranularInterval<DateTime>> SplitByMonths(Interval<DateTime> interval, int monthsCount)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`monthsCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[IEnumerable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **SplitByQuarters(Interval&lt;DateTime&gt;, Int32)**

Splits the interval into sub-intervals of  length and
 the rest, which was less than  in length

```csharp
public static IEnumerable<GranularInterval<DateTime>> SplitByQuarters(Interval<DateTime> interval, int quartersCount)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`quartersCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[IEnumerable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **SplitByHalfYears(Interval&lt;DateTime&gt;, Int32)**

Splits the interval into sub-intervals of  length and
 the rest, which was less than  in length

```csharp
public static IEnumerable<GranularInterval<DateTime>> SplitByHalfYears(Interval<DateTime> interval, int halfYearsCount)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`halfYearsCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[IEnumerable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **SplitByYears(Interval&lt;DateTime&gt;, Int32)**

Splits the interval into sub-intervals of  length and
 the rest, which was less than  in length

```csharp
public static IEnumerable<GranularInterval<DateTime>> SplitByYears(Interval<DateTime> interval, int yearsCount)
```

#### Parameters

`interval` [Interval&lt;DateTime&gt;](./intervals.intervals.interval-1)<br>

`yearsCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

#### Returns

[IEnumerable&lt;GranularInterval&lt;DateTime&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **Subtract&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Subtract<T>(IEnumerable<Interval<T>> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Subtract&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns the difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Subtract<T>(IEnumerable<Interval<T>> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Subtract&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Subtract<T>(Interval<T> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **Subtract&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns the difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> Subtract<T>(Interval<T> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **SymmetricDifference&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the symmetric difference between the specified  intervals

```csharp
public static IEnumerable<Interval<T>> SymmetricDifference<T>(IEnumerable<Interval<T>> enumerable)
```

#### Type Parameters

`T`<br>

#### Parameters

`enumerable` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **SymmetricDifference&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the symmetric difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> SymmetricDifference<T>(IEnumerable<Interval<T>> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **SymmetricDifference&lt;T&gt;(IEnumerable&lt;Interval&lt;T&gt;&gt;, Interval&lt;T&gt;)**

Returns the symmetric difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> SymmetricDifference<T>(IEnumerable<Interval<T>> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **SymmetricDifference&lt;T&gt;(Interval&lt;T&gt;, IEnumerable&lt;Interval&lt;T&gt;&gt;)**

Returns the symmetric difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> SymmetricDifference<T>(Interval<T> left, IEnumerable<Interval<T>> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

### **SymmetricDifference&lt;T&gt;(Interval&lt;T&gt;, Interval&lt;T&gt;)**

Returns the symmetric difference between the specified  and  intervals

```csharp
public static IEnumerable<Interval<T>> SymmetricDifference<T>(Interval<T> left, Interval<T> right)
```

#### Type Parameters

`T`<br>

#### Parameters

`left` Interval&lt;T&gt;<br>

`right` Interval&lt;T&gt;<br>

#### Returns

IEnumerable&lt;Interval&lt;T&gt;&gt;<br>

---

[`< Back`](./)

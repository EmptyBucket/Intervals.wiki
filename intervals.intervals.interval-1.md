[`< Back`](./)

---

# Interval&lt;T&gt;

Namespace: Intervals.Intervals

Represents an interval instance

```csharp
public class Interval<T> : , 
```

#### Type Parameters

`T`<br>

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Interval&lt;T&gt;](./intervals.intervals.interval-1)<br>
Implements IComparable&lt;Interval&lt;T&gt;&gt;, IEquatable&lt;Interval&lt;T&gt;&gt;

## Properties

### **LeftValue**

Left value of the interval

```csharp
public T LeftValue { get; set; }
```

#### Property Value

T<br>

### **RightValue**

Right value of the interval

```csharp
public T RightValue { get; set; }
```

#### Property Value

T<br>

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
public Endpoint<T> Left { get; private set; }
```

#### Property Value

Endpoint&lt;T&gt;<br>

### **Right**

Right endpoint of the interval

```csharp
public Endpoint<T> Right { get; private set; }
```

#### Property Value

Endpoint&lt;T&gt;<br>

## Constructors

### **Interval(Point&lt;T&gt;, Point&lt;T&gt;)**

Initializes a new instance of the 
 with specified  and

```csharp
public Interval(Point<T> leftPoint, Point<T> rightPoint)
```

#### Parameters

`leftPoint` Point&lt;T&gt;<br>

`rightPoint` Point&lt;T&gt;<br>

### **Interval(T, T, IntervalInclusion)**

Initializes a new instance of the 
 with specified ,  and

```csharp
public Interval(T leftValue, T rightValue, IntervalInclusion inclusion)
```

#### Parameters

`leftValue` T<br>

`rightValue` T<br>

`inclusion` [IntervalInclusion](./intervals.intervals.intervalinclusion)<br>

## Methods

### **Deconstruct(Endpoint`1&, Endpoint`1&)**

Deconstructs instance into the specified  and

```csharp
public void Deconstruct(Endpoint`1& left, Endpoint`1& right)
```

#### Parameters

`left` Endpoint`1&<br>

`right` Endpoint`1&<br>

### **Deconstruct(T&, T&, IntervalInclusion&)**

Deconstructs instance into the specified ,  and

```csharp
public void Deconstruct(T& left, T& right, IntervalInclusion& inclusion)
```

#### Parameters

`left` T&<br>

`right` T&<br>

`inclusion` [IntervalInclusion&](./intervals.intervals.intervalinclusion&)<br>

### **IsEmpty()**

Returns true if interval is empty, otherwise returns false

```csharp
public bool IsEmpty()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **CompareTo(Interval&lt;T&gt;)**

Compares this instance to a specified  and returns an indication of their relative values
 First, the instances are compared on the left endpoints, then, if they are equal, on the right

```csharp
public int CompareTo(Interval<T> other)
```

#### Parameters

`other` [Interval&lt;T&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Equals(Interval&lt;T&gt;)**

Returns a value indicating whether this instance is equal to a specified  value

```csharp
public bool Equals(Interval<T> other)
```

#### Parameters

`other` [Interval&lt;T&gt;](./intervals.intervals.interval-1)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **ToString()**

Converts the value of this instance to "{[(,),[,]]}{Left.Value}, {Right.Value}{[(,),[,]]}" format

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

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public Interval<T> <Clone>$()
```

#### Returns

[Interval&lt;T&gt;](./intervals.intervals.interval-1)<br>

---

[`< Back`](./)

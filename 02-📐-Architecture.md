# CsabaDu.DynamicTestData.Core — Architecture

- [Overview](#Overview)  
- [Namespaces](#Namespaces)  
- [Core Test Data Concepts](#Core-Test-Data-Concepts)  # CsabaDu.DynamicTestData.Core — Architecture

- [Overview](#Overview)  
- [Namespaces](#Namespaces)  
- [Core Test Data Concepts](#Core-Test-Data-Concepts)  
- [Type Naming Conventions](#Type-Naming-Conventions)  
- [Interface Segregation](#Interface-Segregation)  
- [Four-layered DTO](#Four-layered-DTO)  
- [TestDataFactory Static Class](#TestDataFactory-Static-Class)  
- [Strategy Enums](#Strategy-Enums)  
- [Self-Documenting Test Case Names](#Self-Documenting-Test-Case-Names)  
- [Template Methods](#Template-Methods)  
- [Conclusion](#Conclusion)  

---

## Overview
**CsabaDu.DynamicTestData.Core** is the foundational module that defines the type system, contracts, and DTOs used to represent test cases across the *CsabaDu.DynamicTestData* ecosystem. Its goals are to make test intent explicit, preserve compile-time safety, enable predictable runtime behavior, and produce traceable, human-readable test case names for deterministic test discovery and diagnostics.

---

## Namespaces
The Core package is organized to separate contracts, concrete types, and supporting utilities:

- **CsabaDu.DynamicTestData.Core.Statics**  
  Strategy enums, static helpers, and conversion utilities.  

- **CsabaDu.DynamicTestData.Core.Interfaces**  
  Contracts for identity, equality, and intent signaling.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes**  
  Concrete DTO records and the hierarchical TestData types.  

![CsabaDu_DynamicTestData_Core_Namespaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Core_Namespaces.svg)  

This namespace layout promotes discoverability and clear responsibilities for adapter authors and consumers.

---

## Core Test Data Concepts
The Core module models test cases as immutable, intent-bearing DTOs. Key concepts:

- **Identity and Equality** — Every test case exposes a stable, human-readable identity and implements semantic equality to support deduplication and grouping.

- **Intent Signaling** — Interfaces explicitly indicate whether a test expects a return value, an exception, or a standard assertion, enabling adapters and runners to route handling appropriately.

- **Type Safety** — Generic interfaces and concrete records enforce compile-time validation of payloads and expected outcomes.

- **Traceability** — Built-in display name generation ties a test method and its data variant to a descriptive label that appears in test output.

- **Separation of Concerns** — DTOs carry data and metadata only; behavior and framework integration are handled by adapters and higher-level packages.  

- **Strategy** — Independent configuration surface that governs how test data is represented when converted into framework-compatible rows.

---

## Type Naming Conventions

**The project uses consistent generic type parameter names** with specific semantic meaning: 

| Type Parameter | Constraint | Usage Context | Purpose |
|---------------|------------|---------------|---------|
| **`TStruct`** | `where TStruct : struct` | Methods and types ending with `Returns` | Non-nullable `ValueType` expected as test return value |
| **`TException`** | `where TException : Exception` | Methods and types ending with `Throws` | Expected `Exception` type to be thrown |
| **`T1`-`T9`** | *(none)* | `ITestData` concrete implementations and test data generation | General purpose test parameters of any type |

**Key characteristics**:  
- **`TStruct`** is exclusively used for value return type scenarios  
- **`TException`** appears only in exception testing contexts  
- **Consistent suffix rules**:  
  - `Returns` → Always uses `TStruct`  
  - `Throws` → Always uses `TException`  

---

## Interface Segregation
The architecture follows the Interface Segregation Principle: small, focused interfaces expose only the members required by a consumer. This minimizes coupling and enables multiple access patterns:

- **Universal contract** via a non-generic base interface for dynamic scenarios.  
- **Specialized contracts** for return and exception expectations that do not pollute the base interface.  
- **Marker interfaces** to enable intent discovery without adding members.

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces.svg)  

---

## Four-layered DTO

The TestData DTOs are organized into four conceptual layers that separate responsibilities and enable both breadth and depth of specialization.

---

### Core
**Role**: The non-generic base contract for all test data.  
**Key concept**: `ITestData` is the universal entry point for adapters that need non-generic access while preserving identity and test case name semantics.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

---

### Depth
**Role**: Progressive vertical specialization through generic type parameters.  
**Structure**: A family of concrete records that scale from single-parameter to nine-parameter variants, including specialized branches for return-value and exception expectations.  
**Examples of branches**:  
- `TestData<T1, ..., T9>` — general purpose test data records  
- `TestDataReturns<TStruct, T1, ..., T9>` — return-value focused records  
- `TestDataThrows<TException, T1, ..., T9>` — exception-focused records

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

---

### Breadth
**Role**: Horizontal specialization via generic interfaces that expose typed contracts across parameter counts.  
**Key concept**: `ITestData<TResult, T1, ..., T9>` family provides consistent, polymorphic contracts so different concrete records implement the same typed interface surface.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Breadth.svg)  

---

### Pattern Matchable
**Role**: Runtime intent discrimination using marker interfaces.  
**Key markers**:  
- `IExpected` as a common marker for expectation-bearing test data  
- `ITestDataReturns` and `ITestDataThrows` to distinguish return vs exception intent  
**Behavior**: Consumers perform pattern matching against these markers to route test cases to the appropriate assertion or execution path.  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

The specialized test data types can be accessed through the `IExpected` interface, and through the inherited corresponding `ITestDataReturns` and `ITestDataThrows` marker interfaces. This enables pattern matching.  

- **Type Discrimination Flow**:  

![CsabaDu_DynamicTestData_TestData_Choice](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---
This architecture enables type-safe test data composition while maintaining intuitive hierarchy, where **each concrete test record can be accessed either through**:  
  - The non-generic `ITestData` base interface for **reflection or dynamic handling**, or  
  - The strongly-typed `ITestData<TExpected, T1, ..., T9>` interface for **compile-time-safe** operations without purpose specialization, or  
  - The specialization marker interfaces `IExpected`, `ITestDataReturns` and `ITestDataThrows` for **specific test case result** expectations, or  
  - The actual concrete generic type for **type-safe** operations.  

---

## `TestDataFactory` Static Class

**TestDataFactory** is the centralized creation point for all test data records within the Core module. This static utility class provides a unified, type‑safe API for constructing the hierarchical DTOs defined in the four‑layered architecture, ensuring consistent instantiation patterns, immutability, and architectural compliance.

---

### Architectural Role
The factory acts as the **architectural gatekeeper** between test case definition and concrete instantiation. It enforces Core standards, interface hierarchies, and naming conventions, while integrating seamlessly with strategy enums and adapter infrastructure.

---

### Key Responsibilities

#### Centralized Creation Logic
TestDataFactory consolidates instantiation into three specialized categories:

---

1. **General Test Data** — `CreateTestData<T1>` through `CreateTestData<T1, ..., T9>`  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestData<T1> CreateTestData<T1>(
        string definition,
        string expected,
        T1? arg1)
    => new(definition, expected, arg1);

    public static TestData<T1, T2> CreateTestData<T1, T2>(
        string definition,
        string expected,
        T1? arg1, T2? arg2)
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

2. **Return Value Specialization** — `CreateTestDataReturns<TStruct, T1, ..., T9>` (constrained to `struct`)  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestDataReturns<TStruct, T1> CreateTestDataReturns<TStruct, T1>(
        string definition,
        TStruct expected,
        T1? arg1)
    where TStruct : struct
    => new(definition, expected, arg1);

    public static TestDataReturns<TStruct, T1, T2> CreateTestDataReturns<TStruct, T1, T2>(
        string definition,
        TStruct expected,
        T1? arg1, T2? arg2)
    where TStruct : struct
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

3. **Exception Expectation** — `CreateTestDataThrows<TException, T1, ..., T9>` (constrained to `Exception`)

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestDataThrows<TException, T1> CreateTestDataThrows<TException, T1>(
        string definition,
        TException expected,
        T1? arg1)
    where TException : Exception
    => new(definition, expected, arg1);

    public static TestDataThrows<TException, T1> CreateTestDataThrows<TException, T1, T2>(
        string definition,
        TException expected,
        T1? arg1, T2? arg2)
    where TException : Exception
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

#### Thread Safety Through Immutability
All factory-created records are immutable (C# record types), ensuring:
- Safe reuse across test runs  
- No race conditions in concurrent execution  
- Stateless, thread-safe creation without synchronization overhead

---

### Architectural Benefits
- **Consistency Enforcement** — All records conform to interface layering and marker contracts  
- **Type Safety** — Compile-time constraints for return and exception types  
- **Framework Readiness** — Predictable structure for adapter consumption  
- **Single Evolution Point** — Centralized logic for future extensions  
- **Thread Safety** — Immutable records and stateless methods support safe concurrency

---

### Performance Considerations
- **Compile-Time Resolution** — Eliminates runtime reflection overhead  
- **Minimal Allocation** — Direct object creation without wrappers  
- **Caching Potential** — Immutable instances can be safely reused and cached

---

## Strategy Enums

**Purpose**: Strategy enums control how TestData is converted into framework rows or argument arrays, enabling adapters to choose representation without altering DTOs.

---

### `ArgsCode`  
  Controls how arguments are extracted from a TestData instance for row generation. Typical modes include full DTO instance, selected properties, or flattened argument arrays.

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public enum ArgsCode
{
    // Indicates that the test data object array contains 
    // the complete 'ITestData' instance.
    // When this code is used, the 'PropsCode' values are ignored.
    Instance,

    // Indicates that the test data object array contains 
    // only specific properties of the 'ITestData' instance.
    // Which properties are included is determined by the 'PropsCode'.
    Properties,
}
```

---

### `PropsCode`  
  Controls which properties are included when exposing test data (for example, payload only, expected only, or all named properties).

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public enum PropsCode
{
    // Includes all properties of the 'ITestData' instance in the test data object array,
    // including the 'TestCaseName' property. This is the most comprehensive inclusion option.
    // For MSTest: 'DynamicDataAttribute.DynamicDataDisplayName' can use
    // 'TestDataFactory.GetDisplayName' to construct the display name.
    TestCaseName,

    // Includes all properties of the 'ITestData' instance except the 'TestCaseName' property.
    // Most common case: Useful when the test case name isn't needed to be contained 
    // by the test data object array.
    Expected,

    // Excludes also the 'Expected' property if the 'ITestData' instance implements
    // 'ITestDataReturns'. Otherwise, the 'Expected' property is included.
    // Useful for NUnit/TestNG style tests returning values
    Returns,

    // Excludes the Expected property if the 'ITestData' instance implements
    // 'ITestDataThrows'. Otherwise, the 'Expected' property is included.
    Throws,
}
```

---

### Conversion contract   
  `ITestData.ToParams(ArgsCode, PropsCode)` is the Core contract that converts a TestData instance into a framework-compatible parameter representation according to the selected strategies.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public object?[] ToParams(
        ArgsCode argsCode,
        PropsCode propsCode)
    {
        object?[] args = ToArgs(argsCode);
        return argsCode switch
        {
            ArgsCode.Instance => args,
            ArgsCode.Properties => propsCode switch
            {
                PropsCode.TestCaseName => args,
                PropsCode.Expected => argsWithoutTestCaseName(),
                PropsCode.Returns => argsWithoutExpectedIf(this is ITestDataReturns),
                PropsCode.Throws => argsWithoutExpectedIf(this is ITestDataThrows),
                _ => throw propsCode.GetInvalidEnumArgumentException(nameof(propsCode)),
            },
            _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
        };

        // Local methods:
        // 'object?[] argsWithoutTestCaseName()'
        // 'object?[] argsWithoutExpectedIf(bool typeMatches)'
    }

    // Overload of the conversion contract that exposes the canonical test case name.
    public object?[] ToParams(
        ArgsCode argsCode,
        PropsCode propsCode,
        out string testCaseName)
    {
        testCaseName = GetTestCaseName();
        return ToParams(argsCode, propsCode);
    }
}
```

---

### Benefits of Strategy
- Flexible representation across frameworks  
- Type-safe, enum-backed configuration  
- Extensible adapter support without altering DTOs  
- Consistent conversion logic across all test data types

---

## Self-Documenting Test Case Names

### Foundational Layer: Identity and Equality
**Core contract**: `INamedTestCase` extends `IEquatable<INamedTestCase>` and is extended by `ITestData`.  
**Responsibilities**:
- Provide a stable, human-readable display name for each test case.  
- Define equality semantics so semantically identical test cases are comparable and deduplicable.  
**Architectural role**: This identity foundation underpins traceability, deterministic discovery, and meaningful diagnostics across frameworks.

![CsabaDu_DynamicTestData_TestData_Foundation](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Foundation.svg)  

---

### Human-Readable Descriptive TestCase Names
Test case names are generated to be concise and expressive. Each name combines the test method with a scenario description and an expectation clause, making failures immediately understandable without inspecting payloads or test code.

---

### Traceable Intrinsic Naming Logic
Naming follows a consistent pattern that appends an expectation clause to the scenario description. Typical expectation clauses include:
- `['Definition' property value] => [descriptive expectation text]` for general positive result expectations  
- `['Definition' property value] => returns [string representation of a non-nullable value]` for return-value assertions  
- `['Definition' property value] => throws [exception runtime type name]` for exception expectations

This intrinsic naming convention ensures that the display name itself communicates the test’s intent and expected outcome.

---

### Display Name Creation Support

The Core package provides a **centralized mechanism** for display name creation through the `TestDataFactory.GetDisplayName` method. This method unifies formatting rules by combining the test method name with the canonical test case name (from `INamedTestCase`). By centralizing this logic, the Core ensures that display names remain **consistent, stable, and predictable** across all DTOs, framework adapters, and consumers, supporting self‑documenting test cases and deterministic discovery.

---

#### Display Name Generation
The `GetDisplayName` method composes a display name by:
- Accepting a test method name and an `object?[]` array  
- The array is typically produced by `ITestData.ToArgs` or `ToParams(ArgsCode, PropsCode.TestCaseName)`  
- Depending on `ArgsCode`:
  - **Instance** → array contains the `ITestData` record; `ToString()` returns `GetTestCaseName()`  
  - **Properties** → array contains property values; first item is the `TestCaseName` property  
- The method combines the test method name with the extracted test case name to produce a traceable, human-readable identifier

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static string? GetDisplayName(
        string? testMethodName,
        params object?[]? args)
    {
        if (string.IsNullOrEmpty(testMethodName)) return null;

        var testCaseName = args?.FirstOrDefault();
        return !string.IsNullOrEmpty(testCaseName?.ToString()) ?
            $"{testMethodName}(testData: {testCaseName})"
            : null;
    }
}
```

---

This mechanism ensures display names are consistent, deterministic, and aligned with the identity/equality foundation (`INamedTestCase`).

![DisplayName_Architect](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/DisplayName_Architect.png)   

---

## Template Methods

The Core package defines template methods that concrete types implement to provide consistent naming and argument extraction behavior:

---

### `string INamedTestCase.GetTestCaseName()`

`GetTestCaseName()` is an **abstract template method** that defines the canonical naming contract for all test data records. It ensures that every `TestData` type produces a uniform, traceable test case name.  

This formatting is supported by the protected helper:

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public abstract string GetTestCaseName();

    protected string GetTestCaseName(string result)
    {
        result = string.IsNullOrWhiteSpace(result) ?
            nameof(result)
            : result;

        string definition = string.IsNullOrWhiteSpace(Definition) ?
            nameof(Definition)
            : Definition;

        return $"{definition} => {result}";
    }
}
```

---

Implementations of `GetTestCaseName()` centralize this `Definition => result` logic, guaranteeing **consistent naming across all `TestData` types**, and supporting the self‑documenting test case system used by `GetDisplayName()` and framework adapters.  

- **`TestData<...>`**
```csharp
public record TestData<T1>(
    string Definition,
    string Expected,
    T1? Arg1)
: TestData(Definition), ITestData<string, T1>
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        string.IsNullOrWhiteSpace(Expected) ?
            nameof(Expected)
            : Expected);

    public string TestCaseName
    => GetTestCaseName();
}
```

---

- **`TestDataReturns<TStruct, ...>`**
```csharp
public abstract record TestDataReturns<TStruct>(
    string Definition,
    TStruct Expected)
: TestData(Definition), ITestDataReturns<TStruct>
where TStruct : struct
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        $"returns {Expected.ToString()
            ?? nameof(Expected)}");

    public string TestCaseName
    => GetTestCaseName();
}
```

---

- **`TestDataThrows<TException, ...>`**
```csharp
public abstract record TestDataThrows<TException>(
    string Definition,
    TException Expected)
: TestData(Definition), ITestDataThrows<TException>
where TException : Exception
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        $"throws {Expected.GetType().Name}");

    public string TestCaseName
    => GetTestCaseName();
}
```

---

### `object?[] ITestData.ToArgs(ArgsCode)`  
  Virtual template method that converts a `TestData` instance into an argument array according to the provided `ArgsCode`. This ensures consistent conversion logic for framework adapters and supports both instance‑based and property‑based strategies.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public virtual object?[] ToArgs(ArgsCode argsCode)
    => argsCode switch
    {
        ArgsCode.Instance => [this],
        ArgsCode.Properties => [GetTestCaseName()],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };
}
```

**Extension Method:** `object?[] Add<T>(this object?[], ArgsCode, T?)`  

**Purpose:**  
Provides a uniform way to append arguments to the base array depending on the `ArgsCode`.  
- `Instance` mode → returns the original array unchanged (record itself already included).  
- `Properties` mode → appends the new argument value to the array.  

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public static class Extensions
{
    public static object?[] Add<T>(
        this object?[] args,
        ArgsCode argsCode,
        T? newArg)
    => argsCode switch
    {
        ArgsCode.Instance => args,
        ArgsCode.Properties => [.. args, newArg],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };
}
```

All overrides of `ToArgs(ArgsCode)` in the derived generic `TestData` records call the `Add<T>` extension method, ensuring consistent argument expansion:

---

- **`TestData<...>`**
```csharp
public record TestData<T1>(string Definition, string Expected, T1? Arg1)
: TestData(Definition), ITestData<string, T1>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestData<T1, T2>(string Definition, string Expected, T1? Arg1, T2? Arg2)
: TestData<T1>(Definition, Expected, Arg1), ITestData<string, T1, T2>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}
```

---

- **`TestDataReturns<TStruct, ...>`**
```csharp
public abstract record TestDataReturns<TStruct>(string Definition, TStruct Expected)
: TestData(Definition), ITestDataReturns<TStruct>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Expected);
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1)
: TestDataReturns<TStruct>(Definition, Expected), ITestData<TStruct, T1>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1, T2? Arg2)
: TestDataReturns<TStruct>(Definition, Expected, T1), ITestData<TStruct, T1, T2>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}

```

---

- **`TestDataThrows<TException, ...>`**
```csharp
public abstract record TestDataThrows<TException>(string Definition, TException Expected)
: TestData(Definition), ITestDataThrows<TException>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Expected);
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1)
: TestDataThrows<TException>(Definition, Expected), ITestData<TException, T1>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1, T2? Arg2)
: TestDataThrows<TException>(Definition, Expected, T1), ITestData<TException, T1, T2>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}
```

---


These template methods form the stable extension points that concrete records implement to participate in display name generation and row conversion.

---

## Conclusion
**CsabaDu.DynamicTestData.Core** defines a compact, expressive, and type-safe foundation for representing test cases. Its layered DTO architecture separates identity, core contracts, vertical and horizontal specialization, and runtime intent discrimination. Self-documenting names and strategy enums provide the traceability and representation flexibility required for robust, framework-agnostic test automation. The Core package intentionally focuses on immutable DTOs, contracts, and conversion primitives; framework integration and execution behavior are implemented by adapters and higher-level packages that consume these Core types.
- [Type Naming Conventions](#Type-Naming-Conventions)  
- [Interface Segregation](#Interface-Segregation)  
- [Four-layered DTO](#Four-layered-DTO)  
- [TestDataFactory Static Class](#TestDataFactory-Static-Class)  
- [Strategy Enums](#Strategy-Enums)  
- [Self-Documenting Test Case Names](#Self-Documenting-Test-Case-Names)  
- [Template Methods](#Template-Methods)  
- [Conclusion](#Conclusion)  

---

## Overview
**CsabaDu.DynamicTestData.Core** is the foundational module that defines the type system, contracts, and DTOs used to represent test cases across the *CsabaDu.DynamicTestData* ecosystem. Its goals are to make test intent explicit, preserve compile-time safety, enable predictable runtime behavior, and produce traceable, human-readable test case names for deterministic test discovery and diagnostics.

---

## Namespaces
The Core package is organized to separate contracts, concrete types, and supporting utilities:

- **CsabaDu.DynamicTestData.Core.Statics**  
  Strategy enums, static helpers, and conversion utilities.  

- **CsabaDu.DynamicTestData.Core.Interfaces**  
  Contracts for identity, equality, and intent signaling.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes**  
  Concrete DTO records and the hierarchical TestData types.  

![CsabaDu_DynamicTestData_Core_Namespaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Core_Namespaces.svg)  

This namespace layout promotes discoverability and clear responsibilities for adapter authors and consumers.

---

## Core Test Data Concepts
The Core module models test cases as immutable, intent-bearing DTOs. Key concepts:

- **Identity and Equality** — Every test case exposes a stable, human-readable identity and implements semantic equality to support deduplication and grouping.

- **Intent Signaling** — Interfaces explicitly indicate whether a test expects a return value, an exception, or a standard assertion, enabling adapters and runners to route handling appropriately.

- **Type Safety** — Generic interfaces and concrete records enforce compile-time validation of payloads and expected outcomes.

- **Traceability** — Built-in display name generation ties a test method and its data variant to a descriptive label that appears in test output.

- **Separation of Concerns** — DTOs carry data and metadata only; behavior and framework integration are handled by adapters and higher-level packages.  

- **Strategy** — Independent configuration surface that governs how test data is represented when converted into framework-compatible rows.

---

## Type Naming Conventions

**The project uses consistent generic type parameter names** with specific semantic meaning: 

| Type Parameter | Constraint | Usage Context | Purpose |
|---------------|------------|---------------|---------|
| **`TStruct`** | `where TStruct : struct` | Methods and types ending with `Returns` | Non-nullable `ValueType` expected as test return value |
| **`TException`** | `where TException : Exception` | Methods and types ending with `Throws` | Expected `Exception` type to be thrown |
| **`T1`-`T9`** | *(none)* | `ITestData` concrete implementations and test data generation | General purpose test parameters of any type |

**Key characteristics**:  
- **`TStruct`** is exclusively used for value return type scenarios  
- **`TException`** appears only in exception testing contexts  
- **Consistent suffix rules**:  
  - `Returns` → Always uses `TStruct`  
  - `Throws` → Always uses `TException`  

---

## Interface Segregation
The architecture follows the Interface Segregation Principle: small, focused interfaces expose only the members required by a consumer. This minimizes coupling and enables multiple access patterns:

- **Universal contract** via a non-generic base interface for dynamic scenarios.  
- **Specialized contracts** for return and exception expectations that do not pollute the base interface.  
- **Marker interfaces** to enable intent discovery without adding members.

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces.svg)  

---

## Four-layered DTO

The TestData DTOs are organized into four conceptual layers that separate responsibilities and enable both breadth and depth of specialization.

---

### Core
**Role**: The non-generic base contract for all test data.  
**Key concept**: `ITestData` is the universal entry point for adapters that need non-generic access while preserving identity and test case name semantics.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

---

### Depth
**Role**: Progressive vertical specialization through generic type parameters.  
**Structure**: A family of concrete records that scale from single-parameter to nine-parameter variants, including specialized branches for return-value and exception expectations.  
**Examples of branches**:  
- `TestData<T1, ..., T9>` — general purpose test data records  
- `TestDataReturns<TStruct, T1, ..., T9>` — return-value focused records  
- `TestDataThrows<TException, T1, ..., T9>` — exception-focused records

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

---

### Breadth
**Role**: Horizontal specialization via generic interfaces that expose typed contracts across parameter counts.  
**Key concept**: `ITestData<TResult, T1, ..., T9>` family provides consistent, polymorphic contracts so different concrete records implement the same typed interface surface.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Breadth.svg)  

---

### Pattern Matchable
**Role**: Runtime intent discrimination using marker interfaces.  
**Key markers**:  
- `IExpected` as a common marker for expectation-bearing test data  
- `ITestDataReturns` and `ITestDataThrows` to distinguish return vs exception intent  
**Behavior**: Consumers perform pattern matching against these markers to route test cases to the appropriate assertion or execution path.  

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

The specialized test data types can be accessed through the `IExpected` interface, and through the inherited corresponding `ITestDataReturns` and `ITestDataThrows` marker interfaces. This enables pattern matching.  

- **Type Discrimination Flow**:  

![CsabaDu_DynamicTestData_TestData_Choice](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---
This architecture enables type-safe test data composition while maintaining intuitive hierarchy, where **each concrete test record can be accessed either through**:  
  - The non-generic `ITestData` base interface for **reflection or dynamic handling**, or  
  - The strongly-typed `ITestData<TExpected, T1, ..., T9>` interface for **compile-time-safe** operations without purpose specialization, or  
  - The specialization marker interfaces `IExpected`, `ITestDataReturns` and `ITestDataThrows` for **specific test case result** expectations, or  
  - The actual concrete generic type for **type-safe** operations.  

---

## `TestDataFactory` Static Class

**TestDataFactory** is the centralized creation point for all test data records within the Core module. This static utility class provides a unified, type‑safe API for constructing the hierarchical DTOs defined in the four‑layered architecture, ensuring consistent instantiation patterns, immutability, and architectural compliance.

---

### Architectural Role
The factory acts as the **architectural gatekeeper** between test case definition and concrete instantiation. It enforces Core standards, interface hierarchies, and naming conventions, while integrating seamlessly with strategy enums and adapter infrastructure.

---

### Key Responsibilities

#### Centralized Creation Logic
TestDataFactory consolidates instantiation into three specialized categories:

---

1. **General Test Data** — `CreateTestData<T1>` through `CreateTestData<T1, ..., T9>`  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestData<T1> CreateTestData<T1>(
        string definition,
        string expected,
        T1? arg1)
    => new(definition, expected, arg1);

    public static TestData<T1, T2> CreateTestData<T1, T2>(
        string definition,
        string expected,
        T1? arg1, T2? arg2)
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

2. **Return Value Specialization** — `CreateTestDataReturns<TStruct, T1, ..., T9>` (constrained to `struct`)  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestDataReturns<TStruct, T1> CreateTestDataReturns<TStruct, T1>(
        string definition,
        TStruct expected,
        T1? arg1)
    where TStruct : struct
    => new(definition, expected, arg1);

    public static TestDataReturns<TStruct, T1, T2> CreateTestDataReturns<TStruct, T1, T2>(
        string definition,
        TStruct expected,
        T1? arg1, T2? arg2)
    where TStruct : struct
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

3. **Exception Expectation** — `CreateTestDataThrows<TException, T1, ..., T9>` (constrained to `Exception`)

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static TestDataThrows<TException, T1> CreateTestDataThrows<TException, T1>(
        string definition,
        TException expected,
        T1? arg1)
    where TException : Exception
    => new(definition, expected, arg1);

    public static TestDataThrows<TException, T1> CreateTestDataThrows<TException, T1, T2>(
        string definition,
        TException expected,
        T1? arg1, T2? arg2)
    where TException : Exception
    => new(definition, expected, arg1, arg2);

    // Additional overloads up to T9.
}
```

---

#### Thread Safety Through Immutability
All factory-created records are immutable (C# record types), ensuring:
- Safe reuse across test runs  
- No race conditions in concurrent execution  
- Stateless, thread-safe creation without synchronization overhead

---

### Architectural Benefits
- **Consistency Enforcement** — All records conform to interface layering and marker contracts  
- **Type Safety** — Compile-time constraints for return and exception types  
- **Framework Readiness** — Predictable structure for adapter consumption  
- **Single Evolution Point** — Centralized logic for future extensions  
- **Thread Safety** — Immutable records and stateless methods support safe concurrency

---

### Performance Considerations
- **Compile-Time Resolution** — Eliminates runtime reflection overhead  
- **Minimal Allocation** — Direct object creation without wrappers  
- **Caching Potential** — Immutable instances can be safely reused and cached

---

## Strategy Enums

**Purpose**: Strategy enums control how TestData is converted into framework rows or argument arrays, enabling adapters to choose representation without altering DTOs.

---

### `ArgsCode`  
  Controls how arguments are extracted from a TestData instance for row generation. Typical modes include full DTO instance, selected properties, or flattened argument arrays.

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public enum ArgsCode
{
    // Indicates that the test data object array contains 
    // the complete 'ITestData' instance.
    // When this code is used, the 'PropsCode' values are ignored.
    Instance,

    // Indicates that the test data object array contains 
    // only specific properties of the 'ITestData' instance.
    // Which properties are included is determined by the 'PropsCode'.
    Properties,
}
```

---

### `PropsCode`  
  Controls which properties are included when exposing test data (for example, payload only, expected only, or all named properties).

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public enum PropsCode
{
    // Includes all properties of the 'ITestData' instance in the test data object array,
    // including the 'TestCaseName' property. This is the most comprehensive inclusion option.
    // For MSTest: 'DynamicDataAttribute.DynamicDataDisplayName' can use
    // 'TestDataFactory.GetDisplayName' to construct the display name.
    TestCaseName,

    // Includes all properties of the 'ITestData' instance except the 'TestCaseName' property.
    // Most common case: Useful when the test case name isn't needed to be contained 
    // by the test data object array.
    Expected,

    // Excludes also the 'Expected' property if the 'ITestData' instance implements
    // 'ITestDataReturns'. Otherwise, the 'Expected' property is included.
    // Useful for NUnit/TestNG style tests returning values
    Returns,

    // Excludes the Expected property if the 'ITestData' instance implements
    // 'ITestDataThrows'. Otherwise, the 'Expected' property is included.
    Throws,
}
```

---

### Conversion contract   
  `ITestData.ToParams(ArgsCode, PropsCode)` is the Core contract that converts a TestData instance into a framework-compatible parameter representation according to the selected strategies.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public object?[] ToParams(
        ArgsCode argsCode,
        PropsCode propsCode)
    {
        object?[] args = ToArgs(argsCode);
        return argsCode switch
        {
            ArgsCode.Instance => args,
            ArgsCode.Properties => propsCode switch
            {
                PropsCode.TestCaseName => args,
                PropsCode.Expected => argsWithoutTestCaseName(),
                PropsCode.Returns => argsWithoutExpectedIf(this is ITestDataReturns),
                PropsCode.Throws => argsWithoutExpectedIf(this is ITestDataThrows),
                _ => throw propsCode.GetInvalidEnumArgumentException(nameof(propsCode)),
            },
            _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
        };

        // Local methods:
        // 'object?[] argsWithoutTestCaseName()'
        // 'object?[] argsWithoutExpectedIf(bool typeMatches)'
    }

    // Overload of the conversion contract that exposes the canonical test case name.
    public object?[] ToParams(
        ArgsCode argsCode,
        PropsCode propsCode,
        out string testCaseName)
    {
        testCaseName = GetTestCaseName();
        return ToParams(argsCode, propsCode);
    }
}
```

---

### Benefits of Strategy
- Flexible representation across frameworks  
- Type-safe, enum-backed configuration  
- Extensible adapter support without altering DTOs  
- Consistent conversion logic across all test data types

---

## Self-Documenting Test Case Names

### Foundational Layer: Identity and Equality
**Core contract**: `INamedTestCase` extends `IEquatable<INamedTestCase>` and is extended by `ITestData`.  
**Responsibilities**:
- Provide a stable, human-readable display name for each test case.  
- Define equality semantics so semantically identical test cases are comparable and deduplicable.  
**Architectural role**: This identity foundation underpins traceability, deterministic discovery, and meaningful diagnostics across frameworks.

![CsabaDu_DynamicTestData_TestData_Foundation](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Foundation.svg)  

---

### Human-Readable Descriptive TestCase Names
Test case names are generated to be concise and expressive. Each name combines the test method with a scenario description and an expectation clause, making failures immediately understandable without inspecting payloads or test code.

---

### Traceable Intrinsic Naming Logic
Naming follows a consistent pattern that appends an expectation clause to the scenario description. Typical expectation clauses include:
- `['Definition' property value] => [descriptive expectation text]` for general positive result expectations  
- `['Definition' property value] => returns [string representation of a non-nullable value]` for return-value assertions  
- `['Definition' property value] => throws [exception runtime type name]` for exception expectations

This intrinsic naming convention ensures that the display name itself communicates the test’s intent and expected outcome.

---

### Display Name Creation Support

The Core package provides a **centralized mechanism** for display name creation through the `TestDataFactory.GetDisplayName` method. This method unifies formatting rules by combining the test method name with the canonical test case name (from `INamedTestCase`). By centralizing this logic, the Core ensures that display names remain **consistent, stable, and predictable** across all DTOs, framework adapters, and consumers, supporting self‑documenting test cases and deterministic discovery.

#### Display Name Generation
The `GetDisplayName` method composes a display name by:
- Accepting a test method name and an `object?[]` array  
- The array is typically produced by `ITestData.ToArgs` or `ToParams(ArgsCode, PropsCode.TestCaseName)`  
- Depending on `ArgsCode`:
  - **Instance** → array contains the `ITestData` record; `ToString()` returns `GetTestCaseName()`  
  - **Properties** → array contains property values; first item is the `TestCaseName` property  
- The method combines the test method name with the extracted test case name to produce a traceable, human-readable identifier

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public static class TestDataFactory
{
    public static string? GetDisplayName(
        string? testMethodName,
        params object?[]? args)
    {
        if (string.IsNullOrEmpty(testMethodName)) return null;

        var testCaseName = args?.FirstOrDefault();
        return !string.IsNullOrEmpty(testCaseName?.ToString()) ?
            $"{testMethodName}(testData: {testCaseName})"
            : null;
    }
}
```

This mechanism ensures display names are consistent, deterministic, and aligned with the identity/equality foundation (`INamedTestCase`).

![DisplayName_Architect](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/DisplayName_Architect.png)   

---

## Template Methods

The Core package defines template methods that concrete types implement to provide consistent naming and argument extraction behavior:

---

### `string INamedTestCase.GetTestCaseName()`

`GetTestCaseName()` is an **abstract template method** that defines the canonical naming contract for all test data records. It ensures that every `TestData` type produces a uniform, traceable test case name.  

This formatting is supported by the protected helper:

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public abstract string GetTestCaseName();

    protected string GetTestCaseName(string result)
    {
        result = string.IsNullOrWhiteSpace(result) ?
            nameof(result)
            : result;

        string definition = string.IsNullOrWhiteSpace(Definition) ?
            nameof(Definition)
            : Definition;

        return $"{definition} => {result}";
    }
}
```

---

Implementations of `GetTestCaseName()` centralize this `Definition => result` logic, guaranteeing **consistent naming across all `TestData` types**, and supporting the self‑documenting test case system used by `GetDisplayName()` and framework adapters.  

- **`TestData<...>`**
```csharp
public record TestData<T1>(
    string Definition,
    string Expected,
    T1? Arg1)
: TestData(Definition), ITestData<string, T1>
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        string.IsNullOrWhiteSpace(Expected) ?
            nameof(Expected)
            : Expected);

    public string TestCaseName
    => GetTestCaseName();
}
```

---

- **`TestDataReturns<TStruct, ...>`**
```csharp
public abstract record TestDataReturns<TStruct>(
    string Definition,
    TStruct Expected)
: TestData(Definition), ITestDataReturns<TStruct>
where TStruct : struct
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        $"returns {Expected.ToString()
            ?? nameof(Expected)}");

    public string TestCaseName
    => GetTestCaseName();
}
```

---

- **`TestDataThrows<TException, ...>`**
```csharp
public abstract record TestDataThrows<TException>(
    string Definition,
    TException Expected)
: TestData(Definition), ITestDataThrows<TException>
where TException : Exception
{
    public override sealed string GetTestCaseName()
    => GetTestCaseName(
        $"throws {Expected.GetType().Name}");

    public string TestCaseName
    => GetTestCaseName();
}
```

---

### `object?[] ITestData.ToArgs(ArgsCode)`  
  Virtual template method that converts a `TestData` instance into an argument array according to the provided `ArgsCode`. This ensures consistent conversion logic for framework adapters and supports both instance‑based and property‑based strategies.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public virtual object?[] ToArgs(ArgsCode argsCode)
    => argsCode switch
    {
        ArgsCode.Instance => [this],
        ArgsCode.Properties => [GetTestCaseName()],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };
}
```

**Extension Method:** `object?[] Add<T>(this object?[], ArgsCode, T?)`  

**Purpose:**  
Provides a uniform way to append arguments to the base array depending on the `ArgsCode`.  
- `Instance` mode → returns the original array unchanged (record itself already included).  
- `Properties` mode → appends the new argument value to the array.  

```csharp
namespace CsabaDu.DynamicTestData.Core.Statics;

public static class Extensions
{
    public static object?[] Add<T>(
        this object?[] args,
        ArgsCode argsCode,
        T? newArg)
    => argsCode switch
    {
        ArgsCode.Instance => args,
        ArgsCode.Properties => [.. args, newArg],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };
}
```

All overrides of `ToArgs(ArgsCode)` in the derived generic `TestData` records call the `Add<T>` extension method, ensuring consistent argument expansion:

---

- **`TestData<...>`**
```csharp
public record TestData<T1>(string Definition, string Expected, T1? Arg1)
: TestData(Definition), ITestData<string, T1>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestData<T1, T2>(string Definition, string Expected, T1? Arg1, T2? Arg2)
: TestData<T1>(Definition, Expected, Arg1), ITestData<string, T1, T2>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}
```

---

- **`TestDataReturns<TStruct, ...>`**
```csharp
public abstract record TestDataReturns<TStruct>(string Definition, TStruct Expected)
: TestData(Definition), ITestDataReturns<TStruct>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Expected);
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1)
: TestDataReturns<TStruct>(Definition, Expected), ITestData<TStruct, T1>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1, T2? Arg2)
: TestDataReturns<TStruct>(Definition, Expected, T1), ITestData<TStruct, T1, T2>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}

```

---

- **`TestDataThrows<TException, ...>`**
```csharp
public abstract record TestDataThrows<TException>(string Definition, TException Expected)
: TestData(Definition), ITestDataThrows<TException>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Expected);
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1)
: TestDataThrows<TException>(Definition, Expected), ITestData<TException, T1>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg1);
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1, T2? Arg2)
: TestDataThrows<TException>(Definition, Expected, T1), ITestData<TException, T1, T2>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => base.ToArgs(argsCode).Add(argsCode, Arg2);
}
```

---


These template methods form the stable extension points that concrete records implement to participate in display name generation and row conversion.

---

## Conclusion
**CsabaDu.DynamicTestData.Core** defines a compact, expressive, and type-safe foundation for representing test cases. Its layered DTO architecture separates identity, core contracts, vertical and horizontal specialization, and runtime intent discrimination. Self-documenting names and strategy enums provide the traceability and representation flexibility required for robust, framework-agnostic test automation. The Core package intentionally focuses on immutable DTOs, contracts, and conversion primitives; framework integration and execution behavior are implemented by adapters and higher-level packages that consume these Core types.
[← 🚀 Quick Start Guide](01-🚀-Quick-Start-Guide) | [↑ 📌 Home](Home) | [🔍 Types →](03-🔍-Types)

---

# CsabaDu.DynamicTestData.Core - Architecture

- [Overview](#Overview)  
- [Core Test Data Concepts](#Core-Test-Data-Concepts)  
- [Type Naming Conventions](#Type-Naming-Conventions)  
- [Namespace Hierarchy](#Namespace-Hierarchy)  
- [Interface Segregation](#Interface-Segregation)  
- [Four-layered DTO](#Four-layered-DTO)  
- [TestData Specialization](#TestData-Specialization)  
- [TestDataFactory Static Class](#TestDataFactory-Static-Class)  
- [Strategy Enums](#Strategy-Enums)  
- [Defensive Guard Methods for Enum Validation](#Defensive-Guard-Methods-for-Enum-Validation)
- [Template Members](#Template-Members)  
- [Self-Documenting Test Case Names](#self-documenting-test-case-names)  
- [CollectionConverter Static Class](#collectionconverter-static-class)  
- [Conclusion](#Conclusion)  

---

## Overview

**CsabaDu.DynamicTestData.Core** is the foundational module that defines the type system, contracts, and DTOs used to represent test cases across the *CsabaDu.DynamicTestData* ecosystem. Its goals are to make test intent explicit, preserve compile-time safety, enable predictable runtime behavior, and produce traceable, human-readable test case names for deterministic test discovery and diagnostics.

---

## Core Test Data Concepts
The Core module models test cases as immutable, intent-bearing DTOs. Key concepts:

- **Identity and Equality** - Every test case exposes a stable, human-readable identity and implements semantic equality to support deduplication and grouping.

- **Intent Signaling** - Interfaces explicitly indicate whether a test expects a return value, an exception, or a standard assertion, enabling adapters and runners to route handling appropriately.

- **Type Safety** - Generic interfaces and concrete records enforce compile-time validation of payloads and expected outcomes.

- **Traceability** - Built-in display name generation ties a test method and its data variant to a descriptive label that appears in test output.

- **Separation of Concerns** - DTOs carry data and metadata only; behavior and framework integration are handled by adapters and higher-level packages.  

- **Strategy** - Independent configuration surface that governs how test data is represented when converted into framework-compatible rows.

---

## Type Naming Conventions

**The project uses consistent generic type parameter names** with specific semantic meaning: 

| Type Parameter | Constraint | Usage Context | Purpose |
|---------------|------------|---------------|---------|
| **`TResult`** | `where TResult : notnull` | All generic `ITestdata` extension | Represents a non-nullable type used as the expected test result or its description |
| **`TStruct`** | `where TStruct : struct` | Methods and types ending with `Returns` | Represents a non-nullable `ValueType` (primitive, enum, or custom struct) expected as the test return value  |
| **`TException`** | `where TException : Exception` | Methods and types ending with `Throws` | Represents the compile type of the expected `Exception` to be thrown |
| **`T1`-`T9`** | *(none)* | `ITestData` concrete implementations and test data generation | General purpose test parameters of any type |
| **`TTestData`** | `where TTestData : notnull, ITestData` | Static `TestData` converters | Type-safe handling of `ITestData` concrete implementations |

**Key characteristics**:  
- **`TResult`** - used by all generic `ITestData` extensions for describing expected outcomes  
- **`TStruct`** - reserved exclusively for value-return scenarios, ensuring compile-time enforcement of non-nullable `ValueType` results  
- **`TException`** - appears only in exception testing contexts  
- **Consistent suffix rules**: 
  - `Returns` → Always uses `TStruct` to denote value-returning test cases  
  - `Throws` → Always uses `TException` to denote exception-expecting test cases  

---


## Namespace Hierarchy
The Core package is organized to separate contracts, concrete types, and supporting utilities:

- **CsabaDu.DynamicTestData.Core.DataStrategyTypes**  
  Strategy enums.  

- **CsabaDu.DynamicTestData.Core.Validators**  
  Static `enum`-validator methods.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes.Interfaces**  
  The `ITestData` interfaces, and contracts for identity, equality, and intent signaling.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes**  
  The concrete hierarchical `TestData` DTO record types.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes.Converters**  
  Static converters of `TestData` and its collections.  

- **CsabaDu.DynamicTestData.Core.TestDataTypes.Factories**  
  Static `TestData` and display name factories.  

![CsabaDu_DynamicTestData_Core_Namespaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Core_Namespaces.svg)  

This namespace layout promotes discoverability and clear responsibilities for adapter authors and consumers.

---


## Interface Segregation
The architecture follows the **Interface Segregation Principle**: small, focused interfaces that expose only the members required by their consumer. This reduces coupling and supports multiple access patterns:

- **Universal contract** via a non-generic base interface for dynamic scenarios.  
- **Specialized generic contract** for enforcing `Expected` property constraint.  
- **Marker interfaces** to enable intent discovery without adding members.

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces.svg)  

---

## Four-layered DTO

The TestData DTOs are organized into four conceptual layers that separate responsibilities and enable both breadth and depth of specialization, and pattern matching.

---

### Base
**Role**: Establish the foundational contract for test data objects and their wrappers, guaranteeing uniform naming and comparability across test frameworks.  
**Key concept**: `INamedTestCase` is the cornerstone interface that binds identity and presentation together. 

![CsabaDu_DynamicTestData_TestData_Base](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Base.svg)  

---

### Core
**Role**: The non-generic base contract for all test data.  
**Key concept**: `ITestData` is the universal entry point for adapters that need non-generic access while preserving identity and test case name semantics.

![CsabaDu_DynamicTestData_TestData_Core](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

---

### Depth
**Role**: Progressive vertical specialization through generic type parameters.  
**Structure**: A family of concrete records that scale from single-parameter to nine-parameter variants, including specialized branches for return-value and exception expectations:   
- `TestData<T1, ..., T9>` - general purpose test data records  
- `TestDataReturns<TStruct, T1, ..., T9>` - return-value focused records  
- `TestDataThrows<TException, T1, ..., T9>` - exception-focused records

![CsabaDu_DynamicTestData_TestData_Depth](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

---

### Pattern Matchable
**Role**: Runtime intent discrimination using marker interfaces.  
**Key markers**:  
- `IExpected` as a common marker for expectation-bearing test data  
- `IReturns` and `IThrows` to distinguish return vs exception intent  
**Behavior**: Consumers perform pattern matching against these markers to route test cases to the appropriate assertion or execution path.  

![v2_TestDataTypes_Markers](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

The specialized test data types can be accessed through the `IExpected` interface, and through the inherited corresponding `IReturns` and `IThrows` marker interfaces. This enables pattern matching.  

- **Type Discrimination Flow**:  

![CsabaDu_DynamicTestData_TestData_Choice](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---
This architecture enables type-safe test data composition while maintaining intuitive hierarchy, where **each concrete test record can be accessed either through**:  
  - The `INamedTestCase` base interface for **identity or equality handling**, or  
  - The non-generic `ITestData` core interface for **reflection or dynamic handling**, or  
  - The specialization marker interfaces `IExpected`, `IReturns` and `IThrows` for **specific test case result** expectations, or  
  - The actual concrete generic type for **type-safe** operations.  

---

## `TestData` Specialization

The **TestData system** is organized into two conceptual layers: the **general scenario depth** and the **specialization depth**. These are **parallel hierarchies**, each inheriting from the generic `ITestData<TResult>` interface, but serving different purposes in test modeling.  

---

### General Scenario  
The **general scenario hierarchy** defines test data records for general-purpose cases. Here, `TResult` is fixed as `string`, representing a **literal expectation of positive behavior** (e.g., descriptive labels or identifiers). Contract (`ITestData<string>`) and concrete records (`TestData<T1..T9>`) model test cases with up to nine typed arguments, while the expected result is expressed as a string. This design ensures **type safety**, **immutability**, and **extensibility**, while keeping test cases explicit and human-readable.  

![CsabaDu_DynamicTestData_TestData_GeneralScenario](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_GeneralScenario.svg)  

---

### Specialization  
The **specialization hierarchy** runs in parallel to the general scenario, explicitly distinguishing between **success** (`Returns`) and **failure** (`Throws`). Success scenarios are constrained to value types (`struct`), while failure scenarios are constrained to exception types (`Exception`). Contracts (`ITestData<TStruct>`, `ITestData<TException>`) extend `IExpected`, and abstract records (`TestDataReturns<TStruct>`, `TestDataThrows<TException>`) enforce fixed outcome prefixes (`"returns"` / `"throws"`) with immutable implementations. Concrete records (`TestDataReturns<TStruct, T1..T9>`, `TestDataThrows<TException, T1..T9>`) scale these abstractions to support up to nine arguments, ensuring **type safety**, **structural symmetry**, and **self-documenting specifications**.  

![CsabaDu_DynamicTestData_TestData_Specialization](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Specialization.svg)  

---

### TestData Depths Comparison  

| Depth            | Purpose                                    | `TResult` Type | Contracts / Records                                | Outcome Prefix | Notes                                                                 |
|------------------|--------------------------------------------|----------------|---------------------------------------------------|----------------|----------------------------------------------------------------------|
| **General**      | Literal expectation of positive behavior   | `string`       | `ITestData<string>` → `TestData<T1..T9>`  | *(none)*       | Used for descriptive labels or identifiers; human-readable outcomes. |
| **Returns**      | Success scenarios (value outcomes)         | `struct`       | `ITestData<TStruct>` → `TestDataReturns<TStruct, T1..T9>` | `"returns"`    | Constrained to value types; immutable records; type-safe success.    |
| **Throws**       | Failure scenarios (exception outcomes)     | `Exception`    | `ITestData<TException>` → `TestDataThrows<TException, T1..T9>` | `"throws"`     | Constrained to exception types; immutable records; type-safe failure.|

---

The **General**, **Returns**, and **Throws** hierarchies are **parallel depths** within the TestData system. Each inherits from `ITestData<TResult>` but serves a distinct role: literal string expectations, value-type success outcomes, or exception-type failure outcomes. Together, they form a **type-safe, symmetrical, and self-documenting framework** for data-driven testing.  

---

### Constraints
- Success scenarios must use **structs** (non-nullable value types).  
- Failure scenarios must use **exceptions**.  
- Abstract records require **concrete implementations**.  
- Immutability **prevents runtime modification** of expectations.  

---

### Types

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces_Specialization](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces_Specialization.svg)  

---

#### Core Interfaces

- **`IExpected`** → Base contract with `ResultPrefix` ("returns"/"throws") and `GetExpected()`.  
- **`ITestData<TResult>`** → Common generic contract exposing strongly-typed `Expected`.  
  - `TestData<...>` - general purpose test data records: constrained to `string`.  
  - `TestDataReturns<TStruct, ...>` - return-value focused records: constrained to value types (`struct`).  
  - `TestDataThrows<TException, ...>` - exception-focused records: constrained to `Exception` types.  
- **`IReturns`** → Success scenario contract.  
- **`IThrows`** → Failure scenario contract.  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes.Intefaces;

// Root contract of Pattern Matchable
public interface IExpected
{
    string ResultPrefix { get; }
    object GetExpected();
}

// 'Returns' specialization
public interface IReturns : IExpected;

// 'Throws' specialization
public interface IThrows : IExpected;

// Generic 'ITestData' specialization
public interface ITestData<out TResult> : ITestData
where TResult : notnull
{
    TResult Expected { get; }
}
```

---

#### Abstract Specialized Records

- **`TestDataReturns<TStruct>`** → Immutable record for success scenarios, constrained to value types, always `"returns"`.  
- **`TestDataThrows<TException>`** → Immutable record for failure scenarios, constrained to exception types, always `"throws"`.  
- Both provide `Definition` + `ResultPrefix` + `Expected` and implement `GetExpected()` for polymorphic handling.  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestDataReturns<TStruct>(
    string Definition,
    TStruct Expected)
: TestData(Definition), ITestData<TStruct>
where TStruct : struct
{
    public string ResultPrefix
    => "returns";

    public object GetExpected()
    => Expected;

    // (Other members here)
}

public abstract record TestDataThrows<TException>(
    string Definition,
    TException Expected)
: TestData(Definition), ITestData<TException>
where TException : Exception
{
    public string ResultPrefix
    => "throws";

    public object GetExpected()
    => Expected;

    // (Other members here)
}
```

---

### Design Patterns
- **Parallel Hierarchy** → Symmetry between `Returns` and `Throws` contracts and records (including general scenario types).  
- **Marker Interfaces** → Enable runtime discrimination of scenario categories.  
- **Covariance** → `out` parameters allow flexible assignment across hierarchies.  
- **Immutable Records** → Guarantee value-based equality, immutability, and safe reuse.  

---

### Benefits
- **Clarity** → Explicit success vs. failure intent.  
- **Type Safety** → Compile-time enforcement of return/exception types.  
- **Consistency** → Uniform structure across all test data.  
- **Extensibility** → Easy to add new specialized records.  
- **Readable Tests** → Reports automatically generate different human readable test names for each test scenario.  

---

The specialization system creates a **robust, symmetrical hierarchy** for success and failure scenarios. By combining marker interfaces, covariance, and immutable records, it ensures test data is **type-safe, self-documenting, and framework-agnostic**.

---

## `TestDataFactory` Static Class  

**TestDataFactory** is the centralized creation point for all test data records within the Core module. This static utility class provides a unified, type-safe API for constructing the hierarchical DTOs defined in the four-layered architecture, ensuring consistent instantiation patterns, immutability, and architectural compliance.  

---

### Architectural Role  
The factory acts as the **architectural gatekeeper** between test case definition and concrete instantiation. It enforces Core standards, interface hierarchies, and naming conventions, while integrating seamlessly with strategy enums and adapter infrastructure.  

---

### Key Responsibilities  

#### Centralized Creation Logic  
TestDataFactory consolidates instantiation into three specialized categories. Importantly, the **parameter sequence is identical across all depths**:  

```
(definition, expected, arg1..arg9)
```

This uniformity guarantees consistency and reduces cognitive load when switching between general, return, and throw scenarios.  

---

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes.Factories;

public static class TestDataFactory
{
    #region TestData<T1, ..., T9>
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

    // Overloads continue up to T9.
    #endregion

    #region TestDataReturns<TStruct, T1, ..., T9>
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

    // Overloads continue up to T9.
    #endregion

    #region TestDataThrows<TException, T1, ..., T9>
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

    // Overloads continue up to T9.
    #endregion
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
- **Uniform Parameter Sequence** - `(definition, expected, arg1..arg9)` across all depths  
- **Consistency Enforcement** - All records conform to interface layering and marker contracts  
- **Type Safety** - Compile-time constraints for return and exception types  
- **Framework Readiness** - Predictable structure for adapter consumption  
- **Single Evolution Point** - Centralized logic for future extensions  
- **Thread Safety** - Immutable records and stateless methods support safe concurrency  

---

### Performance Considerations  
- **Compile-Time Resolution** - Eliminates runtime reflection overhead  
- **Minimal Allocation** - Direct object creation without wrappers  
- **Caching Potential** - Immutable instances can be safely reused and cached  

---

## Strategy Enums

**Purpose**: Strategy enums control how TestData is converted into framework rows or argument arrays, enabling adapters to choose representation without altering DTOs.

---
### Types

- **`ArgsCode`**  
  Controls how arguments are extracted from a TestData instance for row generation. Typical modes include full DTO instance, or a flattened argument array of selected properties of the instance.

- **`PropsCode`**  
  Controls which properties are included when exposing test data (for example, payload only, expected only, or all named properties).

```csharp
namespace CsabaDu.DynamicTestData.Core.DataStrategyTypes;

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

public enum PropsCode
{
    // Includes all properties of the 'ITestData' instance in the test data object array,
    // including the 'TestCaseName'. This is the most comprehensive inclusion option.
    // For MSTest: 'DynamicDataAttribute.DynamicDataDisplayName' can use
    // 'DisplayNameFactory.CreateDisplayName' to construct the display name.
    TestCaseName,

    // Includes all properties of the 'ITestData' instance except 'TestCaseName'.
    // Most common case: Useful when the test case name isn't needed to be contained 
    // by the test data object array.
    Expected,

    // Excludes also the 'Expected' property if the 'ITestData' instance implements
    // 'IReturns'. Otherwise, the 'Expected' property is included.
    // Useful for NUnit/TestNG style tests returning values.
    Returns,

    // Excludes also the 'Expected' property if the 'ITestData' instance implements
    // 'IThrows'. Otherwise, the 'Expected' property is included.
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
                PropsCode.Returns => argsWithoutExpectedIf(this is IReturns),
                PropsCode.Throws => argsWithoutExpectedIf(this is IThrows),
                _ => throw propsCode.GetInvalidEnumArgumentException(nameof(propsCode)),
            },
            _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
        };

        // Local functions:
        // 'object?[] argsWithoutTestCaseName()'
        // 'object?[] argsWithoutExpectedIf(bool typeMatches)'
    }

    // Overload of the conversion contract that defaults to the
    // standard PropsCode.Expected parameterization for convenience.
    public object?[] ToParams(ArgsCode argsCode)
    => ToParams(argsCode, PropsCode.Expected);

    // (Other members here)
}
```

---

### Benefits of Strategy
- Flexible representation across frameworks  
- Type-safe, enum-backed configuration  
- Extensible adapter support without altering DTOs  
- Consistent conversion logic across all test data types

---

## Defensive Guard Methods for Enum Validation

### **Purpose & Context**  
The Core package defines **defensive guard methods** in the `EnumExtensions` static class (`CsabaDu.DynamicTestData.Core.Extensions`) to enforce strict validation of enumeration values. These methods guarantee that only valid `ArgsCode` and `PropsCode` values are accepted at runtime, preventing undefined behavior and ensuring predictable, traceable error handling across all test data conversions.

---

### **Method Specifications**

- **`Defined<TEnum>` - Runtime Enum Validation**  
  - **Purpose:** Ensures that an enum value is defined within its type.  
  - **Behavior:** Returns the original value if valid; otherwise throws a descriptive `InvalidEnumArgumentException`.  
  - **Usage:** Applied to `ArgsCode` and `PropsCode` in conversion methods (`ToArgs`, `ToParams`) to enforce correctness before processing.  

- **`GetInvalidEnumArgumentException<TEnum>` - Standardized Exception Factory**  
  - **Purpose:** Provides a uniform mechanism for constructing `InvalidEnumArgumentException` instances with full diagnostic context.  
  - **Behavior:** Creates an exception containing the parameter name, invalid numeric value, and expected enum type.  
  - **Usage:** Called internally by `Defined<TEnum>` and other validation logic to ensure consistent exception formatting.  

---

```csharp
namespace CsabaDu.DynamicTestData.Core.Extensions;

public static class EnumExtensions
{
    public static TEnum Defined<TEnum>(
        this TEnum enumValue,
        string? paramName)
    where TEnum : struct, Enum
    => Enum.IsDefined(enumValue) ?
        enumValue 
        : throw enumValue.GetInvalidEnumArgumentException(paramName);

    public static InvalidEnumArgumentException GetInvalidEnumArgumentException<TEnum>(
        this TEnum enumValue,
        string? paramName)
    where TEnum : struct, Enum
    => new(paramName, (int)(object)enumValue, typeof(TEnum));
}
```

---

### **Architectural Role**  
- **Validation Backbone:** Acts as guardrails for all enum-driven strategies (`ArgsCode`, `PropsCode`), intercepting invalid values at the entry point of conversion logic.  
- **Consistency & Diagnostics:** Centralizes exception creation so all invalid enum scenarios produce uniform, actionable error messages-simplifying debugging and maintaining integrity.  
- **Fail-Fast Protection:** Enforces fail-fast principles, preventing undefined enum values from propagating into core conversion methods (`ToArgs`, `ToParams`) and causing downstream errors.  

---

The guard methods `Defined<TEnum>` and `GetInvalidEnumArgumentException<TEnum>` are small but **critical defensive components** of the Core architecture. By validating `ArgsCode` and `PropsCode` consistently, they ensure that conversion contracts remain **deterministic, safe, and self-documenting**, reinforcing the stability and reliability of the `CsabaDu.DynamicTestData` ecosystem.

---

## Template Members

The Core package defines template members that concrete types implement to provide consistent naming and argument extraction behavior:

---

### `string INamedTestCase.TestCaseName`

`TestCaseName` is an **abstract template property** that defines the **canonical naming contract** for all `TestData` records. It ensures that every `TestData` type produces a **uniform, traceable test case name**.  

This formatting is supported by the protected `GetTestCaseName` helper method:

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public abstract string TestCaseName { get; }

    protected string GetTestCaseName(string? result)
    {
        var substitute = nameof(Definition);
        var definition = validated(Definition);

        var expected = this as IExpected;
        var isExpected = expected is not null;

        substitute = isExpected ? nameof(expected) : nameof(result);
        result = validated(result);

        return isExpected ?
            $"{definition} => {expected!.ResultPrefix} {result}"
            : $"{definition} => {result}";

        // Local function
        string validated(string? value)
        => string.IsNullOrEmpty(value) ?
            substitute
            : value;
    }

    // (Other members here)
}
```

---

Implementations of `TestCaseName` centralize this `Definition => result` logic, guaranteeing **consistent naming across all `TestData` types**, and supporting the self-documenting test case system used by `CreateDisplayNameDisplayName(string?, object?[])` and framework adapters.  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public record TestData<T1>(
    string Definition,
    string Expected,
    T1? Arg1)
: TestData(Definition), ITestData<string>
{
    public override sealed string TestCaseName
    => GetTestCaseName(Expected);

    // (Other members here)
}

public abstract record TestDataReturns<TStruct>(
    string Definition,
    TStruct Expected)
: TestData(Definition), ITestData<TStruct>
where TStruct : struct
{
    public override sealed string TestCaseName
    => GetTestCaseName(Expected.ToString());

    // (Other members here)
}

public abstract record TestDataThrows<TException>(
    string Definition,
    TException Expected)
: TestData(Definition), ITestData<TException>
where TException : Exception
{
    public override sealed string TestCaseName
    => GetTestCaseName(Expected.GetType().Name);

    // (Other members here)
}
```

---

### `object?[] ITestData.ToArgs(ArgsCode)`  

`ToArgs(ArgsCode)`is a **virtual template method**. It provides a **uniform conversion mechanism** for `TestData` instances into argument arrays.  
This ensures consistent handling across framework adapters and supports both **instance-based** and **property-based** strategies.

- **Conversion Modes**  
  - **`Instance` mode (`ArgsCode.Instance`)**  
    - Returns a new array containing the record instance itself as the only argument.  
      **Direct answer:** The base implementation returns `[this]`.  
  - **`Properties` mode (`ArgsCode.Properties`)**  
    - Returns a new array containing the base property representation.  
      **Direct answer:** The base implementation returns `[TestCaseName]`.  

- **Helper Method** - A protected static helper method `Extend<T>` centralizes the expansion logic:  
  - **`Instance` mode** → returns the original  `baseArgs` array unchanged (since the instance array is complete).  
  - **`Properties` mode** → appends the `newArg` argument to `baseArgs`  to build the property-based argument list.    

This design ensures derived `TestData` records can consistently and predictably extend argument arrays without duplicating branching logic.  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract record TestData(string Definition) : ITestData
{
    public virtual object?[] ToArgs(ArgsCode argsCode)
    => argsCode switch
    {
        ArgsCode.Instance => [this],
        ArgsCode.Properties => [TestCaseName],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };

    protected static object?[] Extend<T>(object?[] baseArgs, T? newArg, ArgsCode argsCode)
    => argsCode switch
    {
        ArgsCode.Instance => baseArgs,
        ArgsCode.Properties => [.. baseArgs, newArg],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };

    // (Other members here)
}
```

---

- **Usage in derived records**
  - **Consistent expansion:** All overrides of `ToArgs(ArgsCode)` in generic derived `TestData` records should call `Extend<T>` to add mode-dependent arguments.  
  - **Instance mode:** Return the instance array; no further extension is applied.  
  - **Properties mode:** Accumulate property values via successive `Extend<T>` calls to form the full property-based argument array.

---

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

#region TestData<...>
public record TestData<T1>(string Definition, string Expected, T1? Arg1)
: TestData(Definition), ITestData<string>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg1, argsCode);

    // (Other members here)
}

public record TestData<T1, T2>(string Definition, string Expected, T1? Arg1, T2? Arg2)
: TestData<T1>(Definition, Expected, Arg1), ITestData<string>
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg2, argsCode);
}

// Continue up to T9.
#endregion

#region TestDataReturns<TStruct, ...>
public abstract record TestDataReturns<TStruct>(string Definition, TStruct Expected)
: TestData(Definition), ITestData<TStruct>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Expected, argsCode);

    // (Other members here)
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1)
: TestDataReturns<TStruct>(Definition, Expected), ITestData<TStruct>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg1, argsCode);
}

public record TestDataReturns<TStruct, T1>(string Definition, TStruct Expected, T1? Arg1, T2? Arg2)
: TestDataReturns<TStruct>(Definition, Expected, T1), ITestData<TStruct>
where TStruct : struct
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg2, argsCode);
}

// Continue up to T9.
#endregion

#region TestDataThrows<TException, ...>
public abstract record TestDataThrows<TException>(string Definition, TException Expected)
: TestData(Definition), ITestData<TException>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Expected, argsCode);

    // (Other members here)
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1)
: TestDataThrows<TException>(Definition, Expected), ITestData<TException>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg1, argsCode);
}

public record TestDataThrows<TException, T1>(string Definition, TException Expected, T1? Arg1, T2? Arg2)
: TestDataThrows<TException>(Definition, Expected, T1), ITestData<TException>
where TException : Exception
{
    public override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs(argsCode), Arg2, argsCode);
}

// Continue up to T9.
#endregion
```

---

These template members form the stable extension points that concrete records implement to participate in display name generation and row conversion.

---

## Self-Documenting Test Case Names

A central capability of *CsabaDu.DynamicTestData.Core* is its support for **self-documenting test case names**. Every test case carries a stable, human-readable identifier that expresses both the scenario definition and the specific data variant being executed. This transforms parameterized tests from opaque, index-based rows into clear, meaningful diagnostics that directly communicate test intent.

This naming system is not an optional feature layered on top of the model. It is a foundational property of the TestData architecture, implemented at the lowest level through the `INamedTestCase` contract and the `NamedTestCase` base class.

![CsabaDu_DynamicTestData_TestData_Foundational](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Foundational.svg)  

---

### **Identity Through Naming**

Each TestData instance exposes a single authoritative identifier:

- `TestCaseName` - an immutable, semantically meaningful name describing the test case.

This name is the basis for:

- equality  
- hashing  
- display formatting  
- deduplication  
- reporting  

The `NamedTestCase` base class seals `Equals`, `GetHashCode`, and `ToString` to ensure that all derived TestData types share the same identity semantics. Two test cases are considered equal if their `TestCaseName` values match, regardless of reference identity. This creates a predictable, stable identity model that works consistently across all specialization families and generic depths.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract class NamedTestCase : INamedTestCase
{
    // 'INamedTestCase' members

    public abstract string TestCaseName { get; }

    public bool ContainedBy(IEnumerable<INamedTestCase>? namedTestCases)
    => namedTestCases?.Any(Equals) == true;

    public string? GetDisplayName(string? testMethodName)
    => CreateDisplayName(testMethodName, TestCaseName);

    public bool Equals(INamedTestCase? other)
    => other?.TestCaseName == TestCaseName;

    // 'Object' overrides

    public override sealed bool Equals(object? obj)
    => Equals(obj as INamedTestCase);

    public override sealed int GetHashCode()
    => TestCaseName.GetHashCode();

    public override sealed string ToString()
    => TestCaseName;

    // Static DisplayName creator method

    public static string? CreateDisplayName(string? testMethodName, params object?[]? args)
    {
        if (string.IsNullOrEmpty(testMethodName)) return null;

        var testCaseName = args?.FirstOrDefault();
        var argToString = testCaseName?.ToString();

        if (string.IsNullOrEmpty(argToString)) return null;

        return $"{testMethodName}(testData: {testCaseName})";
    }
}
```

---

### **Naming Across Specialization Families**

Test case names are produced by the non‑generic `TestData` base class through its internal helper method `GetTestCaseName`. This method constructs the final `TestCaseName` by combining the scenario `Definition` with either a literal result or a typed expected value, depending on whether the instance implements `IExpected`.

The naming logic follows a consistent pattern:
- The scenario definition is always placed on the left side.  
- The outcome (literal or typed) is placed on the right side.  
- If the TestData instance implements `IExpected`, the specialization's `ResultPrefix` (such as *returns* or *throws*) is inserted automatically.  
- If either the definition or the result is missing or empty, a meaningful substitute name is used to avoid producing incomplete or ambiguous identifiers.

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract class TestData(string definition)
: NamedTestCase, ITestData
{
    protected string GetTestCaseName(string? result)
    {
        string substitute = nameof(Definition);
        string definition = validated(Definition);

        var expected = this as IExpected;
        bool isExpected = expected is not null;

        substitute = isExpected ? nameof(expected) : nameof(result);
        result = validated(result);

        return isExpected ?
            $"{definition} => {expected!.ResultPrefix} {result}"
            : $"{definition} => {result}";

        // Local function
        string validated(string? value)
        => string.IsNullOrEmpty(value) ?
            substitute
            : value;
    }

    // Other members here
}
```

---

This produces names of the form:

#### **General Scenario**  
Uses a literal expectation (`string`) to describe the outcome.  
- Example:  
  `Foo does something => Bar behaves as expected`  

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public class TestData<T1>
: TestData, ITestData<string>
{
    public string Expected { get; init; }

    public override sealed string TestCaseName
    => GetTestCaseName(Expected);

    // Other members here
}
```

---

#### **Returns Specialization**  
Represents a successful outcome with a typed expected value.
- Example:  
  `Foo aggregates Bar => returns 42`

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract class TestDataReturns<TStruct>,
: TestData, ITestData<TStruct>, IReturns
where TStruct : struct
{
    public TStruct Expected { get; init; }

    public override sealed string TestCaseName
    => GetTestCaseName(Expected.ToString())

    public string ResultPrefix => "returns";

    // Other members here
}
```

---

#### **Throws Specialization**  
Represents a failure outcome with a typed exception.
- Example:  
  `Invalid Foo and valid Bar => throws RuntimeTypeException`

```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes;

public abstract class TestDataThrows<TException>,
: TestData, ITestData<TException>, IThrows
where TException : Exception
{
    public TException Expected { get; init; }

    public override sealed string TestCaseName
    => GetTestCaseName(Expected.GetType().Name);

    public string ResultPrefix => "throws";

    // Other members here
}

```

---

The concrete TestData types in the Specialization Layer supply the appropriate `ResultPrefix` and the typed `Expected` value, but the **construction of the final name is performed centrally** by the non‑generic `TestData` base class. This ensures that all TestData families—general, returns, and throws—share the same naming rules, formatting conventions, and fallback behavior.

The result is a uniform, predictable naming model that scales across all generic depths and specialization types while maintaining a single, authoritative implementation for name generation.


### **Naming Across Specialization Families**

Each specialization family contributes its own naming conventions while still adhering to the same identity model.

#### **General Scenario**
Uses a literal expectation (`string`) to describe the outcome.

Example:  
`Foo does something => Bar behaves as expected`

#### **Returns Specialization**
Represents a successful outcome with a typed expected value.

Example:  
`Foo aggregates Bar => returns 42`

#### **Throws Specialization**
Represents a failure outcome with a typed exception.

Example:  
`Invalid Foo and valid Bar => throws RuntimeTypeException`

These names are generated by the concrete TestData types in the Specialization Layer, but they all flow through the same identity and display-name infrastructure provided by `NamedTestCase`.

---

### **Semantic Deduplication**

Because equality is defined by `TestCaseName`, the Core can perform **semantic deduplication**.  
The `CollectionConverter` uses this to ensure that only unique test cases are emitted, even if the input collection contains duplicates.

This is particularly valuable when:  
- generating large combinatorial datasets  
- merging multiple TestData sources  
- layering adapters or decorators  
- constructing dynamic test suites  
- working with asynchronous test discovery and execution environments  

This ensures:  
- stable test discovery  
- consistent reporting  
- predictable behavior under concurrency  
- correct grouping and aggregation of test results  

Deduplication is predictable and stable because it is based solely on the semantic meaning of the test case, not on object identity or runtime state. By basing equality solely on the semantic meaning of the test case, the framework guarantees that duplicates are eliminated deterministically, regardless of how or when the underlying objects were created.  

---

### **Display Name Generation**

Test frameworks often require a display name that combines the test method with the specific data instance.  
The Core provides a dedicated formatting helper:

- `GetDisplayName(string? testMethodName)`  
- `CreateDisplayName(string? testMethodName, params object?[]? args)`

These methods produce a display name in the form:

```
{TestMethodName}(testData: {TestCaseName})
```

This ensures that every test case appears in the test runner with a clear, descriptive label that reflects its semantic meaning.

![DisplayName_Architect](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/DisplayName_Architect.png)   

The formatting logic is intentionally simple and deterministic. If either the method name or the test case name is missing or empty, the display name is not produced, preventing misleading or incomplete output.

---

### **Benefits of the Naming Model**

The self-documenting naming system provides several practical advantages:

- **Clarity during test execution** - failures immediately reveal which scenario and data variant were involved.  
- **Traceability** - names map directly to the TestData definitions in code.  
- **Consistency** - all TestData types, regardless of specialization or depth, follow the same naming rules.  
- **Framework neutrality** - display names integrate cleanly with xUnit, NUnit, MSTest, and custom adapters.  
- **Predictable identity** - equality and hashing behave consistently across the entire TestData ecosystem.

---

Self-documenting test case names are a core architectural feature of *CsabaDu.DynamicTestData.Core*.  
They provide a stable identity model, expressive diagnostics, and a uniform naming strategy across all TestData families. By embedding naming and identity directly into the foundational layer, the framework ensures that every test case is both uniquely identifiable and immediately understandable.

---

## `CollectionConverter` Static Class

The **CollectionConverter** is the Core's lightweight transformation engine. Its role is to turn collections of `ITestData` into **framework-ready rows** or **custom output formats**, while remaining completely independent of any test framework.


```csharp
namespace CsabaDu.DynamicTestData.Core.TestDataTypes.Converters;

public static class CollectionConverter
{
    // Converts a collection of 'ITestData' into an enumeration of 
    // parameter arrays (<c>object?[]</c>) suitable for direct consumption by 
    // parameterized test runners (e.g., NUnit, xUnit, MSTest).
    public static IEnumerable<object?[]> Convert<TTestData>(
        this IEnumerable<TTestData> testDataCollection,
        ArgsCode argsCode,
        PropsCode propsCode)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testData.ToParams(argsCode, propsCode));

    /// Converts a collection of 'ITestData' into an enumeration of
    /// parameter arrays using the default 'PropsCode.Expected' semantics.
    public static IEnumerable<object?[]> Convert<TTestData>(
        this IEnumerable<TTestData> testDataCollection,
        ArgsCode argsCode)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testData.ToParams(argsCode));

    // Converts a collection of 'ITestData' into a sequence of custom row objects 
    // using a caller-provided transformation function. This enables integration 
    // with external systems such as test farmework specific data types, 
    // reporting tools, visualizers, or databases.
    public static IEnumerable<TRow> Convert<TTestData, TRow>(
        this IEnumerable<TTestData> testDataCollection,
        Func<TTestData, ArgsCode, string?, TRow> testDataConverter,
        ArgsCode argsCode,
        string? testMethodName)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testDataConverter(
            testData,
            argsCode.Defined(nameof(argsCode)),
            testMethodName));

    // Core transformation routine used by all public 'CollectionConverter' methods. 
    // This method performs semantic deduplication using identity and equality rules.
    private static IEnumerable<TRow> ConvertDistinct<TTestData, TRow>(
        this IEnumerable<TTestData> testDataCollection,
        Func<TTestData, TRow> testDataConverter)
    where TTestData : notnull, ITestData
    {
        ArgumentNullException.ThrowIfNull(testDataCollection, nameof(testDataCollection));
        ArgumentNullException.ThrowIfNull(testDataConverter, nameof(testDataConverter));

        HashSet<INamedTestCase> testCases = [];

        foreach (var testData in testDataCollection)
        {
            // Deduplicate based on INamedTestCase identity/equality semantics
            if (testCases.Add(testData))
            {
                yield return testDataConverter(testData);
            }
        }
    }
}
```

---

### **Key Architectural Responsibilities**

- **Dual-Strategy Conversion**  
  Supports two output pipelines:  
  - **Param-array** (`object?[]`) for MSTest, NUnit, xUnit  
  - **Custom row types** (`TRow`) for adapters, reporting, or external systems  
  This allows the same TestData model to serve multiple consumers without modification.

- **Semantic Deduplication**  
  Uses a `HashSet<INamedTestCase>` to ensure each logical test case is emitted only once.  
  Deduplication is based on **identity and equality semantics**, not object reference, ensuring predictable and meaningful test enumeration.

- **Lazy Streaming**  
  Rows are produced via `yield return`, enabling:  
  - Minimal memory usage  
  - Efficient handling of large datasets  
  - Deferred execution until the framework enumerates the data source  

- **Extension-Method Design**  
  Implemented as extension methods on `IEnumerable<TTestData>`, providing a fluent, discoverable API without imposing inheritance or framework dependencies.

### **Architectural Role**

The CollectionConverter acts as the **narrow waist** of the DynamicTestData architecture:  
a small, stable component that connects the rich TestData type system to a wide variety of consumers.  
It enforces consistency, ensures uniqueness, and provides a flexible transformation layer while keeping the Core clean, predictable, and framework-agnostic.

---

## Conclusion
**CsabaDu.DynamicTestData.Core** defines a compact, expressive, and type-safe foundation for representing test cases. Its layered DTO architecture separates identity, core contracts, vertical and horizontal specialization, and runtime intent discrimination. Self-documenting names and strategy enums provide the traceability and representation flexibility required for robust, framework-agnostic test automation. The Core package intentionally focuses on immutable DTOs, contracts, and conversion primitives; framework integration and execution behavior are implemented by adapters and higher-level packages that consume these Core types.

---

[← 🚀 Quick Start Guide](01-🚀-Quick-Start-Guide) | [↑ Top](#csabadudynamictestdatacore---architecture) | [🔍 Types →](03-🔍-Types)
## Core Concepts

### Test Data Types



- **Standard Test Data**  
  Represents **valid input scenarios** where the test confirms correct behavior or successful construction.  
  *Example display name:*  
  `ConstructorTestMethod(valid parameters => create instance)`  
  → Focus: supplying valid parameters results in a usable object or expected outcome.

- **Returns Test Data**  
  Used for cases that evaluate **method return values** against expected results.  
  *Example display name:*  
  `EqualsTestMethod(this is less than other => returns false)`  
  → Focus: verifying that the method’s return value matches the expected computed result.

- **Throws Test Data**  
  Applied to cases that confirm **exceptions are thrown** under invalid or edge conditions.  
  *Example display name:*  
  `ConstructorTestMethod(null parameter => throws ArgumentException)`  
  → Focus: the display name conveys the scenario and the expected exception type.  
  **Important:** the runtime type (such as `ArgumentNullException`) and detailed properties of the exception (including `Message`, `ParamName`, `InnerException`, etc.) can also be assessed within the test.


---

### Generic Support
The library supports up to 9 generic type parameters (T1 through T9) for test data arguments, providing flexibility for complex test scenarios.
## Namespaces

### CsabaDu.DynamicTestData.Core.Statics
Contains extension methods and utility classes.

### CsabaDu.DynamicTestData.Core.TestDataTypes.Interfaces
Defines the core interfaces for the test data system.

### CsabaDu.DynamicTestData.Core.TestDataTypes
Contains the implementation of test data records.

## Enums

### ArgsCode
Controls how test data is converted to argument arrays.

```csharp
public enum ArgsCode
{
    Instance,   // Returns an object array that contains the 'TestData' instance itself ('PropsCode' value is ignored)
    Properties  // Returns an object array that contains the individual properties of the 'TestData' instance as separate arguments
}
```

### PropsCode
Specifies which properties to include in parameter arrays, when `ArgsCode.Instance` selected.

```csharp
public enum PropsCode
{
    TestCaseName,   // Include all properties
    Expected,       // Exclude 'TestCaseName' property
    Returns,        // Exclude 'Expected' property of 'ITestDataReturns' instances
    Throws          // Exclude 'Expected' property of 'ITestDataThrows' instances
}
```

## Interfaces

### Core Interfaces Hierarchy


![CsabaDu_DynamicTestData_TestDataTypes_Interfaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces.svg)

### INamedTestCase
Base interface for all named test cases.

```csharp
public interface INamedTestCase : IEquatable<INamedTestCase>
{
    bool ContainedBy(IEnumerable<INamedTestCase>? namedTestCases);
    string GetTestCaseName();
}
```

### ITestData
Main interface for all test data types.

```csharp
public interface ITestData : INamedTestCase
{
    string Definition { get; }
    object?[] ToArgs(ArgsCode argsCode);
    object?[] ToParams(ArgsCode argsCode, PropsCode propsCode);
    object?[] ToParams(ArgsCode argsCode, PropsCode propsCode, out string testCaseName);
}
```

### Specialized Interfaces

- **IExpected**: For test data with expected results
- **ITestDataReturns**: For methods that return values
- **ITestDataThrows**: For methods that throw exceptions

## Core Records

### TestData (Abstract Base)
The foundation for all test data types with built-in naming.

```csharp
public abstract record TestData(string Definition) : ITestData
{
    public override sealed string ToString()
    => GetTestCaseName();

    public abstract string GetTestCaseName();

    protected string GetTestCaseName(string result)
    {
        string definition = string.IsNullOrWhiteSpace(Definition) ?
            nameof(Definition)
            : Definition;

        return $"{definition} => {result}";
    }
}
```

### Standard Test Data
For general test cases with string expectations.

```csharp
public record TestData<T1>(string Definition, string Expected, T1? Arg1)
    : TestData(Definition), ITestData<string, T1>
{
    public string TestCaseName
    => GetTestCaseName(
        string.IsNullOrWhiteSpace(Expected) ?
            nameof(Expected)
            : Expected);
}
```

### Returns Test Data
For testing methods that return value types.

```csharp
public abstract record TestDataReturns<TStruct>(string Definition, TStruct Expected)
    : TestData(Definition), ITestDataReturns<TStruct>
    where TStruct : struct
{
    public string TestCaseName
    => GetTestCaseName($"returns {Expected.ToString() ?? nameof(Expected)}");
}
```

### Throws Test Data
For testing methods that throw exceptions.

```csharp
public abstract record TestDataThrows<TException>(string Definition, TException Expected)
    : TestData(Definition), ITestDataThrows<TException>
    where TException : Exception
{
    public string TestCaseName
    => GetTestCaseName($"throws {Expected.GetType().Name}");
}
```

## Factory Methods

### TestDataFactory
Static factory class for creating test data instances with consistent naming.

```csharp
public static class TestDataFactory
{
    // Standard test data
    public static TestData<T1> CreateTestData<T1>(string definition, string expected, T1? arg1)
    public static TestData<T1, T2> CreateTestData<T1, T2>(string definition, string expected, T1? arg1, T2? arg2)
    // ... up to T9

    // Returns test data
    public static TestDataReturns<TStruct, T1> CreateTestDataReturns<TStruct, T1>(
        string definition, TStruct expected, T1? arg1) where TStruct : struct
    // ... up to T9

    // Throws test data
    public static TestDataThrows<TException, T1> CreateTestDataThrows<TException, T1>(
        string definition, TException expected, T1? arg1) where TException : Exception
    // ... up to T9

    // Display name generation
    public static string? GetDisplayName(string? testMethodName, params object?[]? args)
    {
        if (string.IsNullOrEmpty(testMethodName)) return null;

        var testCaseName = args?.FirstOrDefault();
        return !string.IsNullOrEmpty(testCaseName?.ToString()) ?
            $"{testMethodName}(testData: {testCaseName})"
            : null;
    }
}
```

## Design Patterns Analysis

### Overview

The `TestData` record hierarchy implements several design patterns to create a flexible, type-safe test data system. Aligned with the **Four-Layer Test Data Architecture**, it separates data representation, conversion logic, definition, and execution.

### Pattern Summary

| Pattern | Purpose | Key Components |
|---------|---------|----------------|
| **Interface Segregation** | Lightweight, purpose-specific interfaces | `IExpected`, `ITestDataReturns<…>`, `ITestDataThrows<…>` |
| **Data Transfer Object** | Immutable containers for test parameters | All `TestData<…>` record types |
| **Type Hierarchy & Markers** | Four-layer inheritance and specialized interfaces | `ITestData`, `ITestDataReturns<…>`, `ITestDataThrows<…>` |
| **Template Method** | Skeleton for converting records into parameter arrays | `ToArgs()`, `ToParams()` methods |
| **Strategy** | Runtime selection of argument-extraction rules | `ArgsCode`, `PropsCode` parameters |

### 1. Interface Segregation Principle

**Intent:** Provide minimal, role-specific interfaces so clients only depend on what they need.

The interface hierarchy follows the Interface Segregation Principle by providing focused, purpose-specific interfaces:

- **`INamedTestCase`**: Basic naming and equality
- **`ITestData`**: Core test data functionality  
- **`IExpected`**: Expected result contract
- **`ITestDataReturns`/`ITestDataThrows`**: Specialized behavior markers

### 2. Data Transfer Object (DTO) Pattern

**Intent:** To transport test-case data across framework layers without containing business logic.

The test data objects employ a **four-layer inheritance architecture** that separates concerns while enabling type-safe pattern matching. This structure progresses from general to specific, allowing both flexible runtime handling and compile-time type safety.

#### 2.1 Core Interface Layer (The Foundation)
All test data objects are accessed through the non-generic `ITestData` base interface. This foundation extends to generic interfaces that define the expected outcome type (`TResult`), with further specialization for return values (`TStruct`) and exception scenarios (`TException`).

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

#### 2.2 Vertical Inheritance (Type Parameter Depth)
The class hierarchy begins with the non-generic `TestData` base, extended by abstract classes for the three main test types. These are implemented by concrete classes supporting an increasing number of input parameters (from `T1` to `T9`), providing method signature flexibility.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

#### 2.3 Horizontal Specialization (Interface Breadth)
Each concrete class implements its corresponding generic `ITestData<TResult, T1, ...>` interface, creating clear contracts where `TestDataReturns<TStruct, T1>` implements `ITestData<TResult, T1>`, ensuring consistent typing across specializations.

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Breadth.svg)  

#### 2.4 Specialization Markers (For Pattern Matching)
Specialized test data types implement the `IExpected` marker interface, refined into specific markers:
- **`ITestDataReturns`**: Identifies test cases expecting return values
- **`ITestDataThrows`**: Identifies test cases expecting thrown exceptions

![v2_TestDataTypes](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

##### Type Discrimination Flow:

![CsabaDu_DynamicTestData_TestData_Choice](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---
The architecture supports clear runtime type checking through a logical decision flow: from `ITestData` to `IExpected`, then to specific markers (`ITestDataReturns` or `ITestDataThrows`), and finally to concrete implementations.

**Architecture Benefits:**
This architecture enables type-safe test data composition while maintaining an intuitive hierarchy, where each concrete test record can be accessed through multiple interfaces:

- **The non-generic `ITestData` base interface** for reflection or dynamic handling across all test types
- **The strongly-typed `ITestData<TResult, T1, ..., T9>` interface** for compile-time-safe operations without purpose specialization
- **The specialization marker interfaces** (`IExpected`, `ITestDataReturns`, `ITestDataThrows`) for specific test case result expectations and pattern matching
- **The actual concrete generic type** for direct, type-safe operations with full context awareness

This multi-faceted access strategy ensures that test data can be handled appropriately at different framework layers—from high-level dynamic discovery to low-level, type-safe execution—while maintaining clear intent and compile-time safety.

---
---
### 3. Template Method Pattern

**Intent:** Define the skeleton of an algorithm in a base class, deferring specific steps to subclasses.

```csharp
public abstract record TestData
{
    public abstract object?[] ToArgs(ArgsCode argsCode);
    public virtual object?[] ToParams(ArgsCode argsCode, PropsCode propsCode) { … }
    public abstract string GetTestCaseName(); // Template for naming
}
```

### 4. Strategy Pattern

**Intent:** Allow argument-extraction logic to vary at runtime.

The `ArgsCode` and `PropsCode` parameters act as strategies for selecting different data extraction behaviors.


## Test Case Naming System

### Automated Human-Readable Test Names

This project is designed to **automatically generate human-readable descriptive test names** for each test case by combining:

1. **Descriptive test scenarios** (`ITestData.Definition` property value)
2. **Selected test-data-type** specific result mode (e.g., *"returns"*, *"throws"*, or none)  
3. **Primary test parameter** (`ITestData<TResult>.Expected` property's string representation)

### First-Class Concern

Test naming is not just a utility feature, but a core design goal to make tests:

- **Self-validating**: Names match intent and test behavior
- **Equality comparable**: Names are unique and consistent across runs (xUnit.v3 async-safe)
- **Traceable**: Names survive test execution and appear in test runners

### Cross-Framework Support

The system works across test frameworks, ensuring consistent naming conventions:

- Overridden `TestData.ToString()` method provides intrinsic native naming
- Sophisticated naming features through framework-specific extension points
- No reflection hacks or fragile string parsing
- 100% compatible with:
  - Parallel test execution
  - Test filters  
  - Source-controlled data-driven tests

### Display Name Generation

**Supports generating test display names** by optionally combining test method name with test case name.

![DisplayName Architecture](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/Support/DisplayName_Architect.png)

### Framework Integration

**Pre-adapted to support framework-specific display name customization** through each test framework's native injection points:

- **MSTest**: `DynamicDataAttribute`
- **NUnit**: `TestCaseData` 
- **xUnit.v3**: `ITheoryDataRow`

### Naming Examples

```csharp
// Returns test data naming
var returnsTest = TestDataFactory.CreateTestDataReturns<int, int>(
    "Addition with positive numbers", 15, 5, 10);
Console.WriteLine(returnsTest.TestCaseName);
// Output: "Addition with positive numbers => returns 15"

// Throws test data naming  
var throwsTest = TestDataFactory.CreateTestDataThrows<ArgumentNullException, string>(
    "Null parameter validation", new ArgumentNullException("param"), null);
Console.WriteLine(throwsTest.TestCaseName);
// Output: "Null parameter validation => throws ArgumentNullException"

// Standard test data naming
var standardTest = TestDataFactory.CreateTestData<string, int>(
    "String length validation", "Should be at least 5 characters", "hello");
Console.WriteLine(standardTest.TestCaseName);  
// Output: "String length validation => Should be at least 5 characters"
```


---

## Benefits of This Design

### Enhanced Test Readability
- **Self-documenting test cases** with clear intent
- **Consistent naming conventions** across entire test suite
- **Automatic test case identification** in test runners

### Type Safety
- Generic constraints prevent invalid type combinations
- Compile-time checking reduces runtime errors
- IntelliSense provides discoverable API

### Extensibility
- Easy to add new test data types
- Generic system supports up to 9 parameters
- Pattern-based design allows new behaviors

### Cross-Framework Compatibility
- Works with xUnit, NUnit, MSTest
- No framework-specific hacks
- Consistent behavior across test runners

### Maintainability
- Immutable records prevent accidental modification
- Centralized naming logic
- Easy to refactor and extend

## Conclusion

The `DynamicTestData.Core` library provides a robust foundation for creating type-safe, self-documenting test data with automatic human-readable naming. The combination of design patterns, generic type safety, and cross-framework support makes it an ideal choice for complex testing scenarios where test clarity and maintainability are paramount.

The automatic test naming system ensures that tests remain understandable and traceable throughout their lifecycle, while the flexible architecture supports everything from simple unit tests to complex integration testing scenarios.
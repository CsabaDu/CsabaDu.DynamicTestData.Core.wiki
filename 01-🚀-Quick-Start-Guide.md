[← 📖 Introduction](00-📖-Introduction) | [📐 Architecture →](02-📐-Architecture)

---

# CsabaDu.DynamicTestData.Core - Quick Start Guide

[1. Add CsabaDu.DynamicTestData.Core to Your Test Solution](#1-add-csabadudynamictestdatacore-to-your-test-solution)  
[2. Create a Data Source Class](#2-create-a-data-source-class)  
[3. Create Data Source Methods](#3-create-data-source-methods)  
[4. Declare the Data Source in Your Test Class](#4-declare-the-data-source-in-your-test-class)  
[5. Prepare Test Methods & Run Tests](#5-prepare-test-methods--run-tests)  
[A Comprehensive Real-Word Example](#a-comprehensive-real-word-example)  

---

## 1. Add `CsabaDu.DynamicTestData.Core` to Your Test Solution  

You can integrate the Core module into your test project in two ways:  

- **Clone from GitHub**  
  ```text
  https://github.com/CsabaDu/CsabaDu.DynamicTestData.Core.git
  ```  

- **Install via NuGet**  
  Run in the **Package Manager Console**:  
  ```shell
  Install-Package CsabaDu.DynamicTestData.Core
  ```  

---

Once installed, **add `CsabaDu.DynamicTestData.Core` as a dependency** to your test project.  

---
  
## 2. Create a Data Source Class  

For each test class, **define a corresponding data source class**:  

```csharp
public class TestDataSource
{
    // Your data source methods here
}
```

---

## 3. Create Data Source Methods  
Define **methods returning `IEnumerable<object?[]>`** in your data source classes to supply test data to your test methods.

* ### **Create & Add Rows**
  Within the `IEnumerable<object?[]>` returning type methods -  
  - **Declare variables** for the test parameters,  
  - **Set them dynamically** row by row,  
  - **Create and add data** using one of the factory methods of `TestDataFactory` static class:  
    - `CreateTestData` → for positive behavior assertion,  
    - `CreateTestDataReturns` → for returned value assertion,  
    - `CreateTestDataThrows` → for thrown exception asserion  
  - **Convert each** `ITestData` instance into a row with `ToParams` method  
  - **Add rows** with `yield return`  

---

> 🛠️ To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

---

* ### **Usage and Decision Flow**
  Which factory method should you use?   

![CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow.svg)  

---

* ### **Row Structure**  

Each data row must follow a **consistent sequence**:  

1. **`string definition`** → Describes the test case scenario.  
2. **`TResult expected`** → The *non‑nullable* expected outcome:  
   - `string` for general cases (`CreateTestData`).  
   - `ValueType` for return‑based tests (`CreateTestDataReturns`).  
   - `Exception` for throw‑based tests (`CreateTestDataThrows`).  
3. **Test parameters** → Any type, provided in a **consistent order**.  
   - Each row must include **1 to 9 parameters**.  

**Example:**  
```csharp
(string definition, TResult expected, T1? arg1, ..., T9? arg9)
```

---

> 🛠️ The example below uses the **`TestDataReturns<int, string>`** type, where the first generic type parameter (`int`) represents the expected return value. The subsequent parameters define the types of the actual test inputs - in these examples, that’s a single `string` argument.  

---

```csharp
public IEnumerable<object?[]> MyTestDataSourceMethod(ArgsCode argsCode, PropsCode propsCode)
{
    string? fooBar = null;
    string definition = "'null' does nothing";
    int expected = 0;
    yield return testDataToParams();

    fooBar = "foo";
    definition = $"{fooBar} does something";
    ++expected;
    yield return testDataToParams();

    fooBar = "bar";
    definition = $"{fooBar} does something else";
    expected = 42;
    yield return testDataToParams();

    // Local method to create a row in consistent format
    void testDataToParams()
    => TestDataFactory.CreateTestDataReturns(
        definition,
        expected,
        fooBar)
        .ToParams(argsCode, propsCode);
}
```

---

## 4. Declare the Data Source in Your Test Class  

- **Create a test class**  
- **Declare a static instance of your custom data source class**  

---

```csharp
// Example MSTest test class
[TestClass]
public MyTestClass
{
    private static TestDataSource DataSource => new();

    // Test methods using the data source here
}
```

---


## 5. Prepare Test Methods & Run Tests  

In the test class -  

- **Expose test data** via static `IEnumerable<object?[]>` property or method  
- **Initialize** it with one of the following `ArgsCode` options, depending on how you want your test method to receive parameters and how display names should appear:
  - **`ArgsCode.Instance`**
    - The test method receives a single, strongly-typed `TTestData` instance as its parameter.
    - Inputs and expected results are exposed as properties (`Expected`, `Arg1`, `Arg2`, …).
    - Display names are rich and descriptive, generated from the `TestCaseName` property`of the `TTestData` record (via `ToString()`).
    > 🛠️ When using `ArgsCode.Instance`, the `PropsCode` parameter is ignored (initialize with `default`).
  - **`ArgsCode.Properties`**
    - The test method receives multiple parameters directly, mathching the properties of the `TTestData` record.
    - Display names use default formatting based on parameter values.
    > 🛠️ Use `PropsCode.Expected` for second parameter to exclude the `TestCaseName` property from the row.

---

- **Apply the correct attribute** based on your test framework:  
  | Framework | Attribute |  
  |----------|-----------|  
  | MSTest   | `[DynamicData]` |  
  | NUnit    | `[TestCaseSource]` |  
  | xUnit / xUnit.v3 | `[MemberData]` |  

- **Write the test method** and define parameters in accordance with the data strategy:  

---

- **With `ArgsCode.Instance`**:
  - Add a single strongly-typed `testData` parameter of type `ITestData`
  - Access values via properties like `Expected`, `Arg1`, `Arg2`, etc.  

```csharp
private static IEnumerable<object?[]> MyDataSource_Instance
=> DataSource.MyDataSourceMethod(ArgsCode.Instance, default);

[TestMethod, DynamicData(nameof(MyDataSource_Instance))]
public void MyClassTest_DoSomething_returns_Expected(TestDataReturns<int, string> testData)
{
    // Arrange
    var sut = new MyClass();
    var fooBar = testData.Arg1;

    // Act
    var actual = sut.DoSomething(fooBar);

    // Assert
    Assert.AreEqual(testData.Expected, actual);
}

// == VisualStudio Test Explorer will display the test names as: ==
// MyClassTest_DoSomething_returns_Expected('null' does nothing => returns 0)
// MyClassTest_DoSomething_returns_Expected(foo does something => returns 1)
// MyClassTest_DoSomething_returns_Expected(bar does something else => returns 42)
```

---

- **With `ArgsCode.Properties`**:  
  - Add individual parameters in the same order as defined
  - Access them directly by name  


```csharp
private static IEnumerable<object?[]> MyDataSource_Properties
=> DataRowSource.MyDataRowSourceMethod(ArgsCode.Properties, PropsCode.Expected);

[TestMethod, DynamicData(nameof(MyDataSource_Properties))]
public void MyClassTest_Properties_DoSomething_returns_Expected(int expected, string fooBoar)
{
    // Arrange
    var sut = new MyClass();

    // Act
    var actual = sut.DoSomething(fooBar);

    // Assert
    Assert.AreEqual(expected, actual);
}

// == VisualStudio Test Explorer will display the test names as: ==
// MyClassTest_DoSomething_returns_Expected(foobar: null, expected: 0)
// MyClassTest_DoSomething_returns_Expected(foobar: foo, expected: 1)
// MyClassTest_DoSomething_returns_Expected(foobar: bar, expected: 42)
```

---

- Once configured, simply **run the tests**. The framework will consume the generated rows, apply the correct display names, and enforce type‑safe expectations.

Happy Testing and Good Luck!

---

## A Comprehensive Real-Word Example

### A Sample Testable Class

The following sample code is a simple testable class that demonstrates each type of test scenario supported by the framework.

The class is a `BirthDay` class that has a name (`string`) and a date of birth (`DateOnly`). The class implements the `IComparable<BirthDay>` interface to allow comparison based on the date of birth. The class also has a static field for the current date, which is used to validate the date of birth.

```csharp
public class BirthDay : IComparable<BirthDay>
{
    #region Static Fields
    private static readonly DateOnly Today =
        DateOnly.FromDateTime(DateTime.Now);
    public const string GreaterThanTheCurrentDateMessage =
        "Date of birth cannot be greater than the current date.";
    #endregion

    #region Properties
    public string Name { get; init; }
    public DateOnly DateOfBirth { get; init; }
    #endregion

    #region Constructor
    // -----------
    // TEST CASES:
    // -----------
    // - GENERAL -
    // ('creates')
    // -----------
    // Valid name and dateOfBirth is equal with the current day => creates BirthDay instance
    // Valid name and dateOfBirth is greater than the current day => creates BirthDay instance
    // -----------
    // - THROWS -
    // -----------
    // name is null => throws ArgumentNullException
    // name is empty => throws ArgumentException
    // name is white space => throws ArgumentException
    // dateOfBirth is less than the current day => throws ArgumentOutOfRangeException
    public BirthDay(string name, DateOnly dateOfBirth)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(
            name,
            nameof(name));

        if (dateOfBirth > Today)
        {
            throw new ArgumentOutOfRangeException(
                nameof(dateOfBirth),
                GreaterThanTheCurrentDateMessage);
        }

        Name = name;
        DateOfBirth = dateOfBirth;
    }
    #endregion

    #region Methods
    // -----------
    // TEST CASES:
    // -----------
    // - RETURNS -
    // -----------
    // other is null => returns -1
    // this.DateOfBirth is less than other.DateOfBirth => returns -1
    // this.DateOfBirth is equal with other.DateOfBirth => returns 0
    // this.DateOfBirth is greater than other.DateOfBirth => returns 1
    public int CompareTo(BirthDay? other)
    => DateOfBirth.CompareTo(other?.DateOfBirth ?? DateOnly.MaxValue);
    #endregion
}
```
---

### The Test Data Source Class

Create a data source class which covers each `BirthDay` class members with dynamically generated test parameters:

```csharp
using static CsabaDu.DynamicTestData.Core.TestDataTypes.TestDataFactory;

public class BirthDayDataSource(ArgsCode argsCode, PropsCode propsCode)
{
    // Static field for the current date.
    // Used to validate the date of birth.
    private static readonly DateOnly Today =
        DateOnly.FromDateTime(DateTime.Now);

    // 'TestData<DateOnly>' type usage.
    // Valid 'string name' parameter should be declared and initialized
    // within the test method.
    public IEnumerable<object?[]>? GetBirthDayConstructorValidArgs(
        ArgsCode argsCode,
        PropsCode propsCode)
    {
        string expected = "creates BirthDay instance";
        string paramName = "dateOfBirth";

        // Valid name and dateOfBirth is equal with the current day => creates BirthDay instance
        string definition = $"Valid name and {paramName} is equal with the current day";
        DateOnly dateOfBirth = Today;
        yield return testDataToParams();

        // Valid name and dateOfBirth is less than the current day => creates BirthDay instance
        definition = $"Valid name and {paramName} is less than the current day";
        dateOfBirth = Today.AddDays(-1);
        yield return testDataToParams();

        // Local 'testDataToParams' function
        object?[] testDataToParams()
        => CreateTestData(
            definition,
            expected,
            dateOfBirth))
            .ToParams(argsCode, propsCode);
    }

    // 'TestDataReturns<int, DateOnly, BirthDay>' type usage.
    // Valid 'string name' parameter should be declared and initialized
    // within the test method.
    public IEnumerable<object?[]>? GetCompareToArgs(
        ArgsCode argsCode,
        PropsCode propsCode)
    {
        string name = "valid name";
        DateOnly dateOfBirth = Today.AddDays(-1);

        // other is null => returns 1
        string definition = "other is null";
        int expected = -1;
        BirthDay? other = null;
        yield return testDataToParams();

        // this.DateOfBirth is greater than other.DateOfBirth => returns -1
        definition = "this.DateOfBirth is greater than other.DateOfBirth";
        other = new(name, dateOfBirth.AddDays(1));
        yield return testDataToParams();

        // this.DateOfBirth is equal with other.DateOfBirth => return 0
        definition = "this.DateOfBirth is equal with other.DateOfBirth";
        expected = 0;
        other = new(name, dateOfBirth);
        yield return testDataToParams();

        // this.DateOfBirth is less than other.DateOfBirth => returns 1
        definition = "this.DateOfBirth is less than other.DateOfBirth";
        expected = 1;
        other = new(name, dateOfBirth.AddDays(-1));
        yield return testDataToParams();

        // Local 'testDataToParams' function
        object?[] testDataToParams()
        => CreateTestDataReturns(
            definition,
            expected,
            dateOfBirth,
            other)
            .ToParams(argsCode, propsCode);
    }
    
    // 'TestDataThrows<ArgumentException, string>' type usage.
    // Invalid 'DateOnly dateOfBirth' parameter should be declared and initialized
    // within the test method.
    public IEnumerable<object?[]>? GetBirthDayConstructorInvalidArgs(
        ArgsCode argsCode,
        PropsCode propsCode)
    {
        // "name" constructor parameter section
        string paramName = "name";

        // name is null => throws ArguemntNullException
        string definition = $"{paramName} is null";
        string name = null!;
        ArgumentException expected = new ArgumentNullException(paramName);
        yield return testDataToParams();

        // name is empty => throws ArgumentException
        definition = $"{paramName} is empty";
        name = string.Empty;
        string message =
            "The value cannot be an empty string " +
            "or composed entirely of whitespace.";
        expected = new ArgumentException(message, paramName);
        yield return testDataToParams();

        // name is white space => throws ArgumentException
        definition = $"{paramName} is white space";
        name = " ";
        yield return testDataToParams();

        // "dateOfBirth" constructor parameter section
        paramName = "dateOfBirth";

        // dateOfBirth is greater than the current day => throws ArgumentOutOfRangeException
        definition = $"{paramName} is greater than the current day";
        name = "valid name";
        message = BirthDay.GreaterThanTheCurrentDateMessage;
        expected = new ArgumentOutOfRangeException(paramName, message);
        yield return testDataToParams();

        // Local 'testDataToParams' function
        object?[] testDataToParams()
        => CreateTestDataThrows(
            definition,
            expected,
            name)
            .ToParams(argsCode, propsCode);
    }
}
```

---

### Sample Test Classes & Methods

The following sample of **`TestData<DateOnly>`** demonstrates how to generate test display names from object array rows in **MSTest**, which supports custom display names natively when using object arrays as test data rows.

```csharp
using System.Reflection;

namespace CsabaDu.DynamicTestData.SampleCodes.MSTest.UnitTests;

[TestClass]
public sealed class BirthDayTests_MSTest
{
    private static BirthDayDataSource DataSource => new();

    // Constructs a custom display name by combining
    // the test method name with the test case name,
    // which is expected to be the first element in the object array row.
    // The method must be public and static with the exact signature
    // 'string? GetDisplayName(MethodInfo, object?[]?)'
    // to be recognized by MSTest framework. 
    public static string? GetDisplayName(MethodInfo testMethod, object?[] args)
    => DisplayNameFactory.CreateDisplayName(testMethod.Name, args);

    // Uses 'PropsCode.TestCaseName' to embed the test case name
    // as first element into each generated object array row.
    private static IEnumerable<object?[]>? BirthDayConstructorValidArgs
    => DataSource.GetBirthDayConstructorValidArgs(
        ArgsCode.Properties,
        PropsCode.TestCaseName);

    [TestMethod]
    // Assigns the 'DynamicDataAttribute.DynamicDisplayName' property
    // to use the 'GetDisplayName' method for generating test case names.
    [DynamicData(nameof(BirthDayConstructorValidArgs),
        DynamicDataDisplayName = nameof(GetDisplayName))]
    public void Ctor_validArgs_createsInstance(
        // 'testCaseName' is used  by the 'DynamicData' attribute
        // just for display name generation purposes,
        // not used within the test method.
        string testCaseName,
        DateOnly dateOfBirth)
    {
        // Arrange
        string name = "valid name";

        // Act
        var actual = new BirthDay(name, dateOfBirth);
        
        // Assert
        Assert.IsNotNull(actual);
        Assert.AreEqual(name, actual.Name);
        Assert.AreEqual(dateOfBirth, actual.DateOfBirth);
    }
}
```

---

The following sample demonstrates how you can generate custom test display name in **xUnit** with the instances of **`TestDataThrows<ArgumentException, string>`** type as test data rows, using the override sealed `ToString()` method of the base `TestData` record.

```csharp
public class BirthDayTests_xUnit_ExpectedObjectArrayRows : IDisposable
{
    private static BirthDayDataSource DataSource => new();

    // When 'ArgsCode.Instance' is used, ArgsCode.Properies (2nd param) is ignored.
    public static IEnumerable<object?[]>? BirthDayConstructorInvalidArgs
    => DataSource.GetBirthDayConstructorInvalidArgs(
        ArgsCode.Instance
        default);

    [Theory, MemberTestData(nameof(BirthDayConstructorInvalidArgs))]
    public void Ctor_invalidArgs_throwsArgumentException(
        TestDataThrows<ArgumentException, string> testData)
    {
        // Arrange
        DateOnly dateOfBirth = DateOnly.FromDateTime(DateTime.Now).AddDays(1);
        string? name = testData.Arg1;
        void attempt() => _ = new BirthDay(name!, dateOfBirth);
        var expected = testData.Expected;

        // Act
        var actual = Record.Exception(attempt) as ArgumentException;

        // Assert
        Assert.IsType(expected.GetType(), actual);
        Assert.Equal(expected.Message, actual?.Message);
        Assert.Equal(expected.ParamName, actual?.ParamName);
    }
}
```

---

***Note for xUnit Users***  

---

> 🛠️ To ensure that **Test Explorer displays the short method name** (rather than the full signature), add a `xunit.runner.json` configuration file to your test project with the following content:  
 
>```json
>{
>  "$schema": "https://xunit.net/schema/current/xunit.runner.schema.json",
>  "methodDisplay": "method"
>}
>```

---

> 🛠️ Additionally, include the following item group in your `.csproj` file to ensure the configuration file is copied to the output directory:  
> 
>```xml
><ItemGroup>
>  <Content Include="xunit.runner.json" CopyToOutputDirectory="PreserveNewest" />
></ItemGroup>
>```

---

---

[↑ Top](#csabadudynamictestdatacore---quick-start-guide)
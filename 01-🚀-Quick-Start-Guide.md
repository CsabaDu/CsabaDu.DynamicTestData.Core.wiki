[← 📖 Introduction](00-📖-Introduction) | [📐 Architecture →](02-📐-Architecture)

# CsabaDu.DynamicTestData.Core - Quick Start Guide

---
**Integrate **CsabaDu.DynamicTestData** into your test project in five simple steps**:  

### 1. Install the NuGet Package

Run this command in the **NuGet Package Manager Console**:

```shell
Install-Package CsabaDu.DynamicTestData
```

---
  
### 2. Create a Dynamic Data Source Class  

For each test class, **define a corresponding data source class** by extending one of the following:  

| Base Class | Purpose |
|------------|---------|
| `DynamicExpectedObjectArraySource` | Supports generating `IEnumerable<object?[]>` using `yield return` |
| `DynamicExpectedObjectArrayRowSource` | Uses `IDataRowHolder<object?[], TTestData>` to manage rows |

You need to declare a constructor in your extended data source class that accepts an `ArgsCode` parameter for default data strategy settings.  

---
> 🛠️ It is recommended to use a primary constructor for this purpose, ensuring cleaner syntax and better integration with the data source logic.  

---

#### A) **`DynamicExpectedObjectArraySource` class extension**  
  _Quick and lightweight approach with minimal integration overhead._

```csharp
using CsabaDu.DynamicTestData.DynamicDataSources;
using CsabaDu.DynamicTestData.Statics;

public class MyDataSource(ArgsCode argsCode)
  : DynamicExpectedObjectArraySource(argsCode)
{
    // Your data source methods here
}
```

---

#### B) **`DynamicExpectedObjectArrayRowSource` class extension**  
  _Designed for deeper integration and extended feature support._

```csharp
using CsabaDu.DynamicTestData.DynamicDataSources;
using CsabaDu.DynamicTestData.Statics;

public class MyDataRowSource(ArgsCode argsCode)
  : DynamicExpectedObjectArrayRowSource(argsCode)
{
    // Your data source methods here
}
```

---

### 3. Create Data Source Methods  

**Create `IEnumerable<object?[]>` returning type methods** in your data source classes to provide test data.  


* #### **Usage and Decision Flow**

  - **Which concrete `ITestData` type should you use?**   

![CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow.svg)  

---

> 🛠️ The example variants below use the **`TestDataReturns<int, string>`** type, where the first generic type parameter (`int`) represents the expected return value. The subsequent parameters define the types of the actual test inputs - in these examples, that’s a single `string` argument.  

---

* #### **Create & Add Rows**

Within the `IEnumerable<object?[]>` returning type methods -  
- declare variables for the test parameters,  
- set them dynamically row by row, and  
- create and add data -  
  - using **`DynamicExpectedObjectArraySource`**:  
    - Use inherited methods: `TestDataToParams`, `TestDataReturnsToParams`, `TestDataThrowsToParams`  
    - Add rows with `yield return`
  - using **`DynamicExpectedObjectArrayRowSource`**:  
    - Use inherited methods: `Add`, `AddReturns`, `AddThrows`  

---

* #### **Row Structure**

Each row must follow this sequence:
  1. **`string definition`** - description of the test case scenario 
  2. **`TResult expected`** - *non-nullable* expected result: 
     - `string` for general cases ( `Add`, `TestDataToParams`) 
     - `ValueType` for return-based tests (`AddReturns`, `TestDataReturnsToParams`) 
     - `Exception` for throw-based tests (`AddThrows`, `TestDataThrowsToParams`)  
  3. **Test parameters** - any type  
     - Must include **1 to 9 parameters** per row,
     - in **consistent order**  

---
> 🛠️ Represent the expected outcome as a descriptive string when you use a general-purpose `TestData<...>` type.   

---

* #### **Return Rows**

When using **`DynamicExpectedObjectArrayRowSource`**, after the last row added, return rows with **`GetRows(null)`**  

---

> 🛠️ To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

---

#### A) **Example: `MyDataSource` Class Data Source Method**  

```csharp
public IEnumerable<object?[]> MyDataSourceMethod()
{
    string? fooBar = null;
    string definition = "'null' does nothing";
    int expected = 0;
    yield return testDataToParams();

    fooBar = "foo";
    definition = fooBar + " does something";
    ++expected;
    yield return testDataToParams();

    fooBar = "bar";
    definition = fooBar + " does something else";
    expected = 42;
    yield return testDataToParams();

    // Local method to create a row in consistent format
    void testDataToParams() => TestDataReturnsToParams(
        definition,
        expected,
        fooBar);
}
```

---

#### B) **Example: `MyDataRowSource` Class Data Source Method**  

```csharp
public IEnumerable<object?[]> MyDataRowSourceMethod()
{
    string? fooBar = null;
    string definition = "'null' does nothing";
    int expected = 0;
    add();

    fooBar = "foo";
    definition = fooBar + " does something";
    ++expected;
    add();

    fooBar = "bar";
    definition = fooBar + " does something else";
    expected = 42;
    add();

    return GetRows(null);

    // Local method to add a row in consistent format
    void add() => AddReturns(
        definition,
        expected,
        fooBar);
}
```

---

### 4. Declare the Dynamic Data Source in Your Test Class  

- **Create a test class**  
- **Declare a static instance of your custom data source class**  
- **Initialize** it with one of the following `ArgsCode` options, depending on how you want your test method to receive parameters and how display names should appear:
  - **`ArgsCode.Instance`**
    - The test method will receive a single, strongly-typed `TTestData` instance as its parameter.
    - The actual test arguments (e.g., inputs and expected results) are exposed as properties of this instance.
    - This enables rich, descriptive display names based on the `TestCaseName` property of the `TTestData` record, which is surfaced via the overridden `ToString()`.
  - **`ArgsCode.Properties`**
    - The test method will receive multiple parameters directly, corresponding to the properties of the `TTestData` record.
    - This uses default display name formatting based on parameter values.
---
> 🛠️ **Cleanup Requirement**  
> When using `DynamicObjectArrayRowSource`, implement cleanup to reset the internal data holder between test runs:  
> - **MSTest**: Use `[ClassCleanup]`  
> - **NUnit**: Use `[OneTimeTearDown]`  
> - **xUnit / xUnit.v3**: Implement `IDisposable` or `IAsyncLifetime`  
>
> In each case, call `ResetDataHolder()` on the data source instance to ensure a clean state.

---

```csharp
using CsabaDu.DynamicTestData.DynamicDataSources;
using CsabaDu.DynamicTestData.Statics;

// Example MSTest test class
[TestClass]
public MyTestClass
{
    // Static instances of the data sources
    private static MyDataSource DataSource
        => new(ArgsCode.Properties);

    private static MyDataRowSource DataRowSource
        => new(ArgsCode.Instance);

    // Cleanup method to reset the data row holder
    [ClassCleanup]
    public static void Cleanup()
    {
        DataRowSource.ResetDataHolder();
    }

    // Test methods using the data source here
}
```

---


### 5. Prepare Test Methods & Run Tests  

In the test class -  

- **Expose test data** via static `IEnumerable<object?[]>` property or method  

- **Apply the correct attribute** based on your test framework:  
  | Framework | Attribute |  
  |----------|-----------|  
  | MSTest   | `[DynamicData]` |  
  | NUnit    | `[TestCaseSource]` |  
  | xUnit / xUnit.v3 | `[MemberData]` |  

- **Write the test method** and define parameters in accordance with the data strategy:  
  - **With `ArgsCode.Instance`**:
    - Add a single strongly-typed `testData` parameter of type `ITestData`
    - Access values via properties like `Expected`, `Arg1`, `Arg2`, etc.  
  - **With `ArgsCode.Properties`**:
    - Add individual parameters in the same order as defined
    - Access them directly by name  

- **Run test.**

---

```csharp
// Example test data source member for the test method
private static IEnumerable<object?[]> MyDataSourceProperty
    => DataSource.MyDataSourceMethod();

// Example test method with 'ArgsCode.Properties'
[TestMethod, DynamicData(nameof(MyDataSourceProperty))]
public void MyClassTest_Properties_DoSomething_returns_Expected(int expected, string fooBoar)
{
    // Arrange
    var sut = new MyClass();

    // Act
    var actual = sut.DoSomething(fooBar);

    // Assert
    Assert.AreEqual(expected, actual);
}

// Example test data row source member for the test method
private static IEnumerable<object?[]> MyDataRowSourceProperty
    => DataRowSource.MyDataRowSourceMethod();

// Example test method with 'ArgsCode.Instance'
[TestMethod, DynamicData(nameof(MyDataRowSourceProperty))]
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

* ### 🔗 **Explore Examples**

Explore examples in the [Usage](Usage) and [Advanced Usage](Advanced-Usage) sections, or dive into the [Sample Code Library](https://github.com/CsabaDu/CsabaDu.DynamicTestData.SampleCodes) for test framework specific implementations.

Happy Testing and Good Luck!

---

[↑ Top](#csabadudynamictestdatacore---quick-start-guide)


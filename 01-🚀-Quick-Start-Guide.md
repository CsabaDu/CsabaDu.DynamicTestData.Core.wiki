[← 📖 Introduction](00-📖-Introduction) | [📐 Architecture →](02-📐-Architecture)
[← 📖 Introduction](00-📖-Introduction) | [📐 Architecture →](02-📐-Architecture)

# CsabaDu.DynamicTestData.Core - Quick Start Guide

[1. Install the NuGet Package](#1-install-the-nuget-package)  
[2. Create a Data Source Class](#2-create-a-data-source-class)  
[3. Create Data Source Methods](#3-create-data-source-methods)  
[4. Declare the Data Source in Your Test Class](#4-declare-the-data-source-in-your-test-class)  
[5. Prepare Test Methods & Run Tests](#5-prepare-test-methods--run-tests)  

---

### 1. Install the NuGet Package

Run this command in the **NuGet Package Manager Console**:

```shell
Install-Package CsabaDu.DynamicTestData.Core
```

---
  
### 2. Create a Data Source Class  

For each test class, **define a corresponding data source class**:  

```csharp
public class TestDataSource
{
    // Your data source methods here
}
```

---

### 3. Create Data Source Methods  
**Create `IEnumerable<object?[]>` returning type methods** in your data source classes to provide test data.  

* #### **Create & Add Rows**
  Within the `IEnumerable<object?[]>` returning type methods -  
  - declare variables for the test parameters,  
  - set them dynamically row by row, and  
  - create and add data -  
    - Use factory methods of `TestDataFactory` static class: `CreateTestData`, `CreateTestDataReturns`, `CreateTestDataThrows`  
    - Convert the `TestData` instances to rows with `ToParams` method
    - Add rows with `yield return`

---

> 🛠️ Represent the expected outcome as a descriptive string when you use a general-purpose `TestData<...>` type.   

---

* #### **Usage and Decision Flow**
  Which concrete `ITestData` type should you use?   

![CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow.svg)  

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
    definition = fooBar + " does something";
    ++expected;
    yield return testDataToParams();

    fooBar = "bar";
    definition = fooBar + " does something else";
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

> 🛠️ To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

---

### 4. Declare the Data Source in Your Test Class  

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


### 5. Prepare Test Methods & Run Tests  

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
  - **With `ArgsCode.Instance`**:
    - Add a single strongly-typed `testData` parameter of type `ITestData`
    - Access values via properties like `Expected`, `Arg1`, `Arg2`, etc.  
  - **With `ArgsCode.Properties`**:
    - Add individual parameters in the same order as defined
    - Access them directly by name  
- Once configured, simply **run the tests**. The framework will consume the generated rows, apply the correct display names, and enforce type‑safe expectations.

---

```csharp
// Example test data source member for the test method
private static IEnumerable<object?[]> MyDataSource_Instance
    => DataSource.MyDataSourceMethod(ArgsCode.Instance, default);

// Example test method with 'ArgsCode.Instance'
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

// Example test data row source member for the test method
private static IEnumerable<object?[]> MyDataSource_Properties
    => DataRowSource.MyDataRowSourceMethod(ArgsCode.Properties, PropsCode.Expected);

// Example test method with 'ArgsCode.Properties'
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

* ### 🔗 **Explore Examples**

Explore examples in the [Usage](Usage) and [Advanced Usage](Advanced-Usage) sections, or dive into the [Sample Code Library](https://github.com/CsabaDu/CsabaDu.DynamicTestData.SampleCodes) for test framework specific implementations.

Happy Testing and Good Luck!

---

[↑ Top](#csabadudynamictestdatacore---quick-start-guide)
# CsabaDu.DynamicTestData.Core - Quick Start Guide

[1. Install the NuGet Package](#1-install-the-nuget-package)  
[2. Create a Data Source Class](#2-create-a-data-source-class)  
[3. Create Data Source Methods](#3-create-data-source-methods)  
[4. Declare the Data Source in Your Test Class](#4-declare-the-data-source-in-your-test-class)  
[5. Prepare Test Methods & Run Tests](#5-prepare-test-methods--run-tests)  

---

### 1. Install the NuGet Package

Run this command in the **NuGet Package Manager Console**:

```shell
Install-Package CsabaDu.DynamicTestData.Core
```

---
  
### 2. Create a Data Source Class  

For each test class, **define a corresponding data source class**:  

```csharp
public class TestDataSource
{
    // Your data source methods here
}
```

---

### 3. Create Data Source Methods  
**Create `IEnumerable<object?[]>` returning type methods** in your data source classes to provide test data.  

* #### **Create & Add Rows**
  Within the `IEnumerable<object?[]>` returning type methods -  
  - declare variables for the test parameters,  
  - set them dynamically row by row, and  
  - create and add data -  
    - Use factory methods of `TestDataFactory` static class: `CreateTestData`, `CreateTestDataReturns`, `CreateTestDataThrows`  
    - Convert the `TestData` instances to rows with `ToParams` method
    - Add rows with `yield return`

---

> 🛠️ Represent the expected outcome as a descriptive string when you use a general-purpose `TestData<...>` type.   

---

* #### **Usage and Decision Flow**
  Which concrete `ITestData` type should you use?   

![CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_UsageAndDecisionFlow.svg)  

---

> 🛠️ The example below uses the **`TestDataReturns<int, string>`** type, where the first generic type parameter (`int`) represents the expected return value. The subsequent parameters define the types of the actual test inputs - in these examples, that’s a single `string` argument.  

---

```csharp
using CsabaDu.DynamicTestData.Statics;
using static CsabaDu.DynamicTestData.TestDataTypes.TestDataFactory;

public IEnumerable<object?[]> MyTestDataSourceMethod(ArgsCode argsCode, PropsCode propsCode)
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
    void testDataToParams()
    => CreateTestDataReturns(
        definition,
        expected,
        fooBar)
        .ToParams(argsCode, propsCode);
}
```

---

> 🛠️ To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

---

### 4. Declare the Data Source in Your Test Class  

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


### 5. Prepare Test Methods & Run Tests  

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
  - **With `ArgsCode.Instance`**:
    - Add a single strongly-typed `testData` parameter of type `ITestData`
    - Access values via properties like `Expected`, `Arg1`, `Arg2`, etc.  
  - **With `ArgsCode.Properties`**:
    - Add individual parameters in the same order as defined
    - Access them directly by name  
- Once configured, simply **run the tests**. The framework will consume the generated rows, apply the correct display names, and enforce type‑safe expectations.

---

```csharp
// Example test data source member for the test method
private static IEnumerable<object?[]> MyDataSource_Instance
    => DataSource.MyDataSourceMethod(ArgsCode.Instance, default);

// Example test method with 'ArgsCode.Instance'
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

// Example test data row source member for the test method
private static IEnumerable<object?[]> MyDataSource_Properties
    => DataRowSource.MyDataRowSourceMethod(ArgsCode.Properties, PropsCode.Expected);

// Example test method with 'ArgsCode.Properties'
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

* ### 🔗 **Explore Examples**

Explore examples in the [Usage](Usage) and [Advanced Usage](Advanced-Usage) sections, or dive into the [Sample Code Library](https://github.com/CsabaDu/CsabaDu.DynamicTestData.SampleCodes) for test framework specific implementations.

Happy Testing and Good Luck!

---

[↑ Top](#csabadudynamictestdatacore---quick-start-guide)
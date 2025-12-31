[← 📖 Introduction](00-📖-Introduction) | [↑ 📌 Home](Home) | [📐 Architecture →](02-📐-Architecture)

---

# CsabaDu.DynamicTestData.Core - Quick Start Guide

[1. Add CsabaDu.DynamicTestData.Core to Your Test Solution](#1-add-csabadudynamictestdatacore-to-your-test-solution)  
[2. Create a Data Source Class](#2-create-a-data-source-class)  
[3. Create Data Source Methods](#3-create-data-source-methods)  
[4. Declare the Data Source in Your Test Class](#4-declare-the-data-source-in-your-test-class)  
[5. Prepare Test Methods & Run Tests](#5-prepare-test-methods--run-tests)  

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
  - **Add data** with `yield return`  

>---
> 🛠️ To ensure **parameter order consistency** and enhance **readability**, it is recommended to define **local methods** within your data source methods.  

>---

* ### **Usage and Decision Flow**
  Which factory method should you use?   

![CsabaDu_DynamicTestData_TestData_UsageDecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_UsageDecisionFlow.svg)  

---

* ### **Row Structure**  

Each data row must follow a **consistent sequence**:  

1. **`string definition`** → Describes the test case scenario.  
2. **Expected test result** → The *non-nullable* expected outcome:  
   - `string` for general cases (`CreateTestData`).  
   - `ValueType` for return-based tests (`CreateTestDataReturns`).  
   - `Exception` for throw-based tests (`CreateTestDataThrows`).  
3. **Test parameters** → Any type, provided in a **consistent order**.  
   - Each row must include **1 to 9 parameters**.  

**Examples:**  
```csharp
// 'CreateTestData'
CreateTestData(string definition, string result, T1? arg1, ..., T9? arg9);

// 'CreateTestDataReturns'
CreateTestDataReturns(string definition, TStruct expected, T1? arg1, ..., T9? arg9);

// 'CreateTestDataThrows'
CreateTestDataThrows(string definition, TException expected, T1? arg1, ..., T9? arg9);
```

>---
> 🛠️ The example below uses the **`TestDataReturns<int, string>`** type, where the first generic type parameter (`int`) represents the expected return value. The subsequent parameters define the types of the actual test inputs - in these examples, that’s a single `string` argument.  

>---

```csharp
public IEnumerable<object?[]> MyTestDataSourceMethod()
{
    string? fooBar = null;
    string definition = "'null' does nothing";
    int expected = 0;
    yield return createTestData();

    fooBar = "foo";
    definition = $"{fooBar} does something";
    ++expected;
    yield return createTestData();

    fooBar = "bar";
    definition = $"{fooBar} does something else";
    expected = 42;
    yield return createTestData();

    // Local method to create a row in consistent format
    void createTestData()
    => TestDataFactory.CreateTestDataReturns(
        definition,
        expected,
        fooBar);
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

---

- **Apply the correct attribute** based on your test framework:  
  | Framework | Attribute |  
  |----------|-----------|  
  | MSTest   | `[DynamicData]` |  
  | NUnit    | `[TestCaseSource]` |  
  | xUnit / xUnit.v3 | `[MemberData]` |  

- **Write the test method** 

```csharp
private static IEnumerable<object?[]> MyTestDataSource
=> DataSource.MyTestDataSourceMethod();

[TestMethod, DynamicData(nameof(MyTestDataSource))]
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
// MyClassTest_DoSomething_returns_Expected(testData: 'null' does nothing => returns 0)
// MyClassTest_DoSomething_returns_Expected(testData: foo does something => returns 1)
// MyClassTest_DoSomething_returns_Expected(testData: bar does something else => returns 42)
```

---

- Simply **run the tests**. The framework will consume the generated rows, apply the correct display names, and enforce type-safe expectations.

---

![CsabaDu_DynamicTestData_RowGeneration_DecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_RowGeneration_DecisionFlow.svg)

Explore real-world examples in the [Sample Codes](https://github.com/CsabaDu/CsabaDu.DynamicTestData.Core/wiki/05-%F0%9F%93%9A-Sample-Codes) section for test framework specific implementations of each `TestData` type.

Happy Testing and Good Luck!

---

[← 📖 Introduction](00-📖-Introduction) | [↑ Top](#csabadudynamictestdatacore---quick-start-guide) | [📐 Architecture →](02-📐-Architecture)
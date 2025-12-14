[← 🌍 Project Ecosystem](04-🌍-Project-Ecosystem)

---
[← 🌍 Project Ecosystem](04-🌍-Project-Ecosystem)

---

# CsabaDu.DynamicTestData.Core - Sample Codes

- [A Sample Testable Class](#a-sample-testable-class)
- [The Test Data Source Class](#the-test-data-source-class)
- [Sample Test Classes & Methods](#sample-test-classes--methods)
  - [Using General-Purpose TestData Type with ArgsCode.Instance in NUnit](#using-general-purpose-testdata-type-with-argsCodeinstance-in-nunit)
  - [xUnit Test Exposing Display Name with the ToString Method of a TestDataThrows Type](#xunit-test-exposing-display-name-with-the-tostring-method-of-a-testdatathrows-type)

## A Sample Testable Class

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

## The Test Data Source Class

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
}
```

---

## Sample Test Classes & Methods

The `IEnumerable<object?[]>`-returning methods of the data source class can be used directly with any test framework. They support two parameterization strategies:

- **`ArgsCode.Instance`**  
  Produces arrays containing the `ITestData` record instance.  
  → This use case results in the **custom display name**.

- **`ArgsCode.Properties, PropsCode.Expected`**  
  Produces arrays based on property values excluding `TestCaseName`.  
  → This use case results in the **default display name**.  


The following code samples illustrate one example method for each test framework.  

---

### Using General-Purpose `TestData` Type with `ArgsCode.Instance` in *NUnit*  

```csharp
[TestFixture]
public sealed class BirthdayTests_NUnit
{
    // Test data source instance.
    private static BirthDayDataSource DataSource => new();

    // When 'ArgsCode.Instance' is used, ArgsCode.Properies (2nd param) is ignored.
    public static IEnumerable<object?[]>? BirthDayConstructorValidArgs
    => DataSource.GetBirthDayConstructorValidArgs(
        ArgsCode.Instance,
        default);

    [TestCaseSource(nameof(BirthDayConstructorValidArgs))]
    public void Ctor_validArgs_createsInstance(TestData<DateOnly> testData)
    {
        // Arrange
        string name = "valid name";
        DateOnly dateOfBirth = testData.Arg1;

        // Act
        var actual = new BirthDay(name, dateOfBirth);

        // Assert
        using (Assert.EnterMultipleScope())
        {
            Assert.That(actual, Is.Not.Null);
            Assert.That(actual.Name, Is.EqualTo(name));
            Assert.That(actual.DateOfBirth, Is.EqualTo(dateOfBirth));
        }
    }
}
```

---

###  Using `TestDataThrows` Type with `ArgsCode.Properties` in *MSTest*  

```csharp
[TestClass]
public sealed class BirthDayTests_MSTest
{
    private static BirthDayDataSource DataSource => new()

    private static IEnumerable<object?[]>? BirthDayConstructorInvalidArgs
    => DataSource.GetBirthDayConstructorInvalidArgs(
        ArgsCode.Properies,
        PropsCode.Expected);

    [TestMethod, DynamicData(nameof(BirthDayConstructorInvalidArgs))]
    public void Ctor_invalidArgs_throwsArgumentException(
        ArgumentException expected,
        string? name)
    {
        // Arrange
        // Second parameter is set with invalid value
        // because it will be validated just if first one is valid.
        DateOnly dateOfBirth = DateOnly.FromDateTime(DateTime.Now).AddDays(1);
        void attempt() => _ = new BirthDay(name!, dateOfBirth);

        // Act
        try
        {
            attempt();
            Assert.Fail(
                $"Expected {expected.GetType().Name} was not thrown.");
        }
        // Assert
        catch (ArgumentException actual)
        {
            // Asserts the runtime type of the thrown exception
            Assert.IsInstanceOfType(actual, expected.GetType());
            Assert.AreEqual(expected.ParamName, actual.ParamName);
            Assert.AreEqual(expected.Message, actual.Message);
        }
        // Guard
        catch (Exception ex)
        {
            Assert.Fail(
                $"Unexpected exception type: {ex.GetType().Name}");
        }
    }
}
```

---

###  Using `TestDataReturns` Type with `ArgsCode.Instance` in *xUnit*  

```csharp
public class BirthDayTests_xUnit
{
    private static BirthDayDataSource DataSource => new()

    public static IEnumerable<object?[]>? CompareToArgs
    => DataSource.GetCompareToArgs(
        ArgsCode.Instance,
        default);

    [Theory, MemberData(nameof(CompareToArgs))]
    public void CompareTo_validArgs_returnsExpected(
        TestDataReturns<int, DateOnly, BirthDay> testData)
    {
        // Arrange
        string name = "valid name";
        var dateOfBirth = testData.Arg1;
        BirthDay sut = new(name, dateOfBirth);
        var other = testData.Args2;

        // Act
        var actual = sut.CompareTo(other);

        // Assert
        Assert.Equal(testData.Expected, actual);
    }
}
```

>---
>***Note for xUnit Users***  
>
>---
> 🛠️ To ensure that **Test Explorer displays the short method name** (rather than the full signature), add a `xunit.runner.json` configuration file to your test project with the following content:  
>```json
>{
>   "$schema": "https://xunit.net/schema/current/xunit.runner.schema.json",
>   "methodDisplay": "method"
>}
>```
>---
> 🛠️ Additionally, include the following item group in your `.csproj` file to ensure the configuration file is copied to the output directory:  
> 
>```xml
><ItemGroup>
>   <Content Include="xunit.runner.json" CopyToOutputDirectory="PreserveNewest" />
></ItemGroup>
>```
>---

---

## Support for Test Framework-Specific Features

Data strategy enums enable seamless integration of data source methods with test-framework-specific features, supported by helper utilities. Most test frameworks provide features that dynamically capture a custom display name for each row, thereby supporting the CsabaDu.DynamicTestData.Core framework’s descriptive display names. The examples below showcase several distinct integrations across different frameworks.

---

### Supporting `GetDisplayName` Method of *MSTest*
(Using `TestData`)

The following sample of **`TestData<DateOnly>`** demonstrates how to generate test display names from object array rows in **MSTest**, which supports custom display names natively when using object arrays as test data rows.

```csharp
[TestClass]
public sealed class BirthDayTests_MSTest_GetDisplayName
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

### Supporting `TheoryDataRow` Type of *xUnit.v3*  
(Using `TestDataThrows`)

The following sample demonstrates how you can generate custom test display name in **xUnit** with the instances of **`TestDataThrows<ArgumentException, string>`** type as test data row, using the override sealed `ToString()` method of the base `TestData` record.

```csharp

public static class TheoryDataConverter
{
    public static TheoryData<TheoryDataRow> Convert(
        Func<ArgsCode, PropsCode, IEnumerable<object?[]>> getDataCollection,
        string dataSourceMethodName,
        string? testMethodName,
        ArgsCode argsCode)
    {
        var dataCollection = getDataCollection(
            ArgsCode.Instance,
            default)
            ?? throw new ArgumentNullException(dataSourceMethodName);

        var theoryData = new TheoryData<TheoryDataRow>();

        foreach (var data in dataCollection)
        {
            var testData = data?[0] as ITestData
                ?? throw new ArgumentException(
                    "Invalid result: expected 'IEnumerable<object?[]>' with arrays " +
                    "whose first element is an 'ITestData' instance.",
                    dataSourceMethodName);
            var row = testData.ToParams(
                argsCode,
                PropsCode.Expected);
            var displayName = DisplayNameFactory.CreateDisplayName(
                testMethodName,
                testData.TestCaseName);

            theoryData.Add(new TheoryDataRow(row)
            {
                TestDisplayName = displayName,
            });
        }

        return theoryData;
    }
}
```

---

```csharp
public class BirthDayTests_xUnit_v3_TheoryData
{
    private static BirthDayDataSource DataSource => new();

    // Test data collection is converted into 'TheoryData<onject?[]>' type of xUnit.
    public static TheoryData<TheoryDataRow> BirthDayConstructorInvalidArgs
    => TheoryDataConverter.Convert(
        DataSource.GetBirthDayConstructorInvalidArgs,
        nameof(DataSource.GetBirthDayConstructorInvalidArgs)
        nameof(Ctor_invalidArgs_throwsArgumentException)
        ArgsCode.Properties);

    [Theory, MemberData(nameof(BirthDayConstructorInvalidArgs))]
    public void Ctor_invalidArgs_throwsArgumentException(
        ArgumentException expected,
        string name)
    {
        // Arrange
        var dateOfBirth = DateOnly.FromDateTime(DateTime.Now).AddDays(1);
        void attempt() => _ = new BirthDay(name!, dateOfBirth);

        // Act
        // Records the thrown exception as compile-time-defined type of the
        // generic argument of the 'TestDataThrows<TException>' base type
        var actual = Record.Exception(attempt) as ArgumentException;

        // Assert
        // Asserts the runtime type of the thrown exception
        Assert.IsType(expected.GetType(), actual);
        Assert.Equal(expected.Message, actual?.Message);
        Assert.Equal(expected.ParamName, actual?.ParamName);
    }
}
```

---

### Supporting `TestCaseData` Type of *NUnit*  
(Using `TestDataReturns`)

```csharp
public static class TestCaseDataConverter
{
    public static IEnumerable<TestCaseData>Convert(
        Func<ArgsCode, PropsCode, IEnumerable<object?[]>> getDataCollection,
        string dataSourceMethodName,
        string? testMethodName,
        ArgsCode argsCode)
    {
        var dataCollection = getDataCollection(
            ArgsCode.Instance,
            default)
            ?? throw new ArgumentNullException(dataSourceMethodName);

        foreach (var data in dataCollection)
        {
            var testData = data?[0] as ITestData
                ?? throw new ArgumentException(
                    "Invalid result: expected 'IEnumerable<object?[]>' with arrays " +
                    "whose first element is an 'ITestData' instance.",
                    dataSourceMethodName);
            var row = testData.ToParams(
                argsCode,
                PropsCode.Returns);
            var testCaseName = testData.TestCaseName;
            var displayName = DisplayNameFactory.CreateDisplayName(
                testMethodName,
                testCaseName);
            var testCaseData =
                new TestCaseData(row)
                .SetDescription(testCaseName)
                .SetName(displayName);

            yield return testData is IReturns returns ?
                testCaseData.Returns(returns.GetExpected())
                : testCaseData;
        }
    }
}
```

---

```csharp
[TestFixture]
public class BirthdayTests_NUnit_TestCaseData
{
    private static BirthDayDataSource DataSource => new();

    private static IEnumerable<TestCaseData>? CompareToArgs
    => TestCaseDataConverter.Convert(
        DataSource.GetCompareToArgs,
        nameof(DataSource.GetCompareToArgs),
        nameof(CompareTo_validArgs_returnsExpected)
        ArgsCode.Properties);

    [TestCaseSource(nameof(CompareToArgs))]
    public int CompareTo_validArgs_returnsExpected(
        DateOnly dateOfBirth,
        BirthDay? other)
    {
        // Arrange
        string name = "valid name";
        BirthDay sut = new(name, dateOfBirth);

        // Act & Assert
        return sut.CompareTo(other);
    }
}

```

---

[↑ Top](#csabadudynamictestdatacore---sample-codes)


# CsabaDu.DynamicTestData.Core - Sample Codes

- [A Sample Testable Class](#a-sample-testable-class)
- [The Test Data Source Class](#the-test-data-source-class)
- [Sample Test Classes & Methods](#sample-test-classes--methods)
  - [Using General-Purpose TestData Type with ArgsCode.Instance in NUnit](#using-general-purpose-testdata-type-with-argsCodeinstance-in-nunit)
  - [xUnit Test Exposing Display Name with the ToString Method of a TestDataThrows Type](#xunit-test-exposing-display-name-with-the-tostring-method-of-a-testdatathrows-type)

## A Sample Testable Class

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

## The Test Data Source Class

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
}
```

---

## Sample Test Classes & Methods

The `IEnumerable<object?[]>`-returning methods of the data source class can be used directly with any test framework. They support two parameterization strategies:

- **`ArgsCode.Instance`**  
  Produces arrays containing the `ITestData` record instance.  
  → This use case results in the **custom display name**.

- **`ArgsCode.Properties, PropsCode.Expected`**  
  Produces arrays based on property values excluding `TestCaseName`.  
  → This use case results in the **default display name**.  


The following code samples illustrate one example method for each test framework.  

---

### Using General-Purpose `TestData` Type with `ArgsCode.Instance` in *NUnit*  

```csharp
[TestFixture]
public sealed class BirthdayTests_NUnit
{
    // Test data source instance.
    private static BirthDayDataSource DataSource => new();

    // When 'ArgsCode.Instance' is used, ArgsCode.Properies (2nd param) is ignored.
    public static IEnumerable<object?[]>? BirthDayConstructorValidArgs
    => DataSource.GetBirthDayConstructorValidArgs(
        ArgsCode.Instance,
        default);

    [TestCaseSource(nameof(BirthDayConstructorValidArgs))]
    public void Ctor_validArgs_createsInstance(TestData<DateOnly> testData)
    {
        // Arrange
        string name = "valid name";
        DateOnly dateOfBirth = testData.Arg1;

        // Act
        var actual = new BirthDay(name, dateOfBirth);

        // Assert
        using (Assert.EnterMultipleScope())
        {
            Assert.That(actual, Is.Not.Null);
            Assert.That(actual.Name, Is.EqualTo(name));
            Assert.That(actual.DateOfBirth, Is.EqualTo(dateOfBirth));
        }
    }
}
```

---

###  Using `TestDataThrows` Type with `ArgsCode.Properties` in *MSTest*  

```csharp
[TestClass]
public sealed class BirthDayTests_MSTest
{
    private static BirthDayDataSource DataSource => new()

    private static IEnumerable<object?[]>? BirthDayConstructorInvalidArgs
    => DataSource.GetBirthDayConstructorInvalidArgs(
        ArgsCode.Properies,
        PropsCode.Expected);

    [TestMethod, DynamicData(nameof(BirthDayConstructorInvalidArgs))]
    public void Ctor_invalidArgs_throwsArgumentException(
        ArgumentException expected,
        string? name)
    {
        // Arrange
        // Second parameter is set with invalid value
        // because it will be validated just if first one is valid.
        DateOnly dateOfBirth = DateOnly.FromDateTime(DateTime.Now).AddDays(1);
        void attempt() => _ = new BirthDay(name!, dateOfBirth);

        // Act
        try
        {
            attempt();
            Assert.Fail(
                $"Expected {expected.GetType().Name} was not thrown.");
        }
        // Assert
        catch (ArgumentException actual)
        {
            // Asserts the runtime type of the thrown exception
            Assert.IsInstanceOfType(actual, expected.GetType());
            Assert.AreEqual(expected.ParamName, actual.ParamName);
            Assert.AreEqual(expected.Message, actual.Message);
        }
        // Guard
        catch (Exception ex)
        {
            Assert.Fail(
                $"Unexpected exception type: {ex.GetType().Name}");
        }
    }
}
```

---

###  Using `TestDataReturns` Type with `ArgsCode.Instance` in *xUnit*  

```csharp
public class BirthDayTests_xUnit
{
    private static BirthDayDataSource DataSource => new()

    public static IEnumerable<object?[]>? CompareToArgs
    => DataSource.GetCompareToArgs(
        ArgsCode.Instance,
        default);

    [Theory, MemberData(nameof(CompareToArgs))]
    public void CompareTo_validArgs_returnsExpected(
        TestDataReturns<int, DateOnly, BirthDay> testData)
    {
        // Arrange
        string name = "valid name";
        var dateOfBirth = testData.Arg1;
        BirthDay sut = new(name, dateOfBirth);
        var other = testData.Args2;

        // Act
        var actual = sut.CompareTo(other);

        // Assert
        Assert.Equal(testData.Expected, actual);
    }
}
```

>---
>***Note for xUnit Users***  
>
>---
> 🛠️ To ensure that **Test Explorer displays the short method name** (rather than the full signature), add a `xunit.runner.json` configuration file to your test project with the following content:  
>```json
>{
>   "$schema": "https://xunit.net/schema/current/xunit.runner.schema.json",
>   "methodDisplay": "method"
>}
>```
>---
> 🛠️ Additionally, include the following item group in your `.csproj` file to ensure the configuration file is copied to the output directory:  
> 
>```xml
><ItemGroup>
>   <Content Include="xunit.runner.json" CopyToOutputDirectory="PreserveNewest" />
></ItemGroup>
>```
>---

---

## Support for Test Framework-Specific Features

Data strategy enums enable seamless integration of data source methods with test-framework-specific features, supported by helper utilities. The examples below demonstrate several distinct integrations.

---

### Supporting `GetDisplayName` Method of *MSTest*
(Using `TestData`)

The following sample of **`TestData<DateOnly>`** demonstrates how to generate test display names from object array rows in **MSTest**, which supports custom display names natively when using object arrays as test data rows.

```csharp
[TestClass]
public sealed class BirthDayTests_MSTest_GetDisplayName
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

### Supporting `TheoryDataRow` Type of *xUnit.v3*  
(Using `TestDataThrows`)

The following sample demonstrates how you can generate custom test display name in **xUnit** with the instances of **`TestDataThrows<ArgumentException, string>`** type as test data row, using the override sealed `ToString()` method of the base `TestData` record.

```csharp

public static class TheoryDataConverter
{
    public static TheoryData<TheoryDataRow> Convert(
        Func<ArgsCode, PropsCode, IEnumerable<object?[]>> getDataCollection,
        string dataSourceMethodName,
        string? testMethodName,
        ArgsCode argsCode)
    {
        var dataCollection = getDataCollection(
            ArgsCode.Instance,
            default)
            ?? throw new ArgumentNullException(dataSourceMethodName);

        var theoryData = new TheoryData<TheoryDataRow>();

        foreach (var data in dataCollection)
        {
            var testData = data?[0] as ITestData
                ?? throw new ArgumentException(
                    "Invalid result: expected 'IEnumerable<object?[]>' with arrays " +
                    "whose first element is an 'ITestData' instance.",
                    dataSourceMethodName);
            var row = testData.ToParams(
                argsCode,
                PropsCode.Expected);
            var displayName = DisplayNameFactory.CreateDisplayName(
                testMethodName,
                testData.TestCaseName);

            theoryData.Add(new TheoryDataRow(row)
            {
                TestDisplayName = displayName,
            });
        }

        return theoryData;
    }
}
```

---

```csharp
public class BirthDayTests_xUnit_v3_TheoryData
{
    private static BirthDayDataSource DataSource => new();

    // Test data collection is converted into 'TheoryData<onject?[]>' type of xUnit.
    public static TheoryData<TheoryDataRow> BirthDayConstructorInvalidArgs
    => TheoryDataConverter.Convert(
        DataSource.GetBirthDayConstructorInvalidArgs,
        nameof(DataSource.GetBirthDayConstructorInvalidArgs)
        nameof(Ctor_invalidArgs_throwsArgumentException)
        ArgsCode.Properties);

    [Theory, MemberData(nameof(BirthDayConstructorInvalidArgs))]
    public void Ctor_invalidArgs_throwsArgumentException(
        ArgumentException expected,
        string name)
    {
        // Arrange
        var dateOfBirth = DateOnly.FromDateTime(DateTime.Now).AddDays(1);
        void attempt() => _ = new BirthDay(name!, dateOfBirth);

        // Act
        // Records the thrown exception as compile-time-defined type of the
        // generic argument of the 'TestDataThrows<TException>' base type
        var actual = Record.Exception(attempt) as ArgumentException;

        // Assert
        // Asserts the runtime type of the thrown exception
        Assert.IsType(expected.GetType(), actual);
        Assert.Equal(expected.Message, actual?.Message);
        Assert.Equal(expected.ParamName, actual?.ParamName);
    }
}
```

---

### Supporting `TestCaseData` Type of *NUnit*  
(Using `TestDataReturns`)

```csharp
public static class TestCaseDataConverter
{
    public static IEnumerable<TestCaseData>Convert(
        Func<ArgsCode, PropsCode, IEnumerable<object?[]>> getDataCollection,
        string dataSourceMethodName,
        string? testMethodName,
        ArgsCode argsCode)
    {
        var dataCollection = getDataCollection(
            ArgsCode.Instance,
            default)
            ?? throw new ArgumentNullException(dataSourceMethodName);

        foreach (var data in dataCollection)
        {
            var testData = data?[0] as ITestData
                ?? throw new ArgumentException(
                    "Invalid result: expected 'IEnumerable<object?[]>' with arrays " +
                    "whose first element is an 'ITestData' instance.",
                    dataSourceMethodName);
            var row = testData.ToParams(
                argsCode,
                PropsCode.Returns);
            var testCaseName = testData.TestCaseName;
            var displayName = DisplayNameFactory.CreateDisplayName(
                testMethodName,
                testCaseName);
            var testCaseData =
                new TestCaseData(row)
                .SetDescription(testCaseName)
                .SetName(displayName);

            yield return testData is IReturns returns ?
                testCaseData.Returns(returns.GetExpected())
                : testCaseData;
        }
    }
}
```

---

```csharp
[TestFixture]
public class BirthdayTests_NUnit_TestCaseData
{
    private static BirthDayDataSource DataSource => new();

    private static IEnumerable<TestCaseData>? CompareToArgs
    => TestCaseDataConverter.Convert(
        DataSource.GetCompareToArgs,
        nameof(DataSource.GetCompareToArgs),
        nameof(CompareTo_validArgs_returnsExpected)
        ArgsCode.Properties);

    [TestCaseSource(nameof(CompareToArgs))]
    public int CompareTo_validArgs_returnsExpected(
        DateOnly dateOfBirth,
        BirthDay? other)
    {
        // Arrange
        string name = "valid name";
        BirthDay sut = new(name, dateOfBirth);

        // Act & Assert
        return sut.CompareTo(other);
    }
}

```

---

[↑ Top](#csabadudynamictestdatacore---sample-codes)


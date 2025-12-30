[← 📐 Architecture](02-📐-Architecture) | [↑ 📌 Home](Home) | [🌍 Project Ecosystem →](04-🌍-Project-Ecosystem)

---

# CsabaDu.DynamicTestData.Core - Types

- [DataStrategyTypes](#DataStrategyTypes)  
- [Validators](#Validators)  
- [TestDataTypes.Interfaces](#TestDataTypesInterfaces)  
- [TestDataTypes](#TestDataTypes)  
- [TestDataTypes.Factories](#TestDataTypesFactories)  
- [TestDataTypes.Converters](#TestDataTypesConverters)  

---

## DataStrategyTypes

Strategy enums that control how `ITestData` is converted, displayed, and exported by the Conversion Pipeline.  

---

### `ArgsCode` enum
- **Purpose:** Controls how a `TestData` instance is represented in the test-data `object[]` used for row generation.  
- **Modes:**  
  - **Instance** — the array contains the complete `ITestData` instance as a single element; `PropsCode` is ignored.  
  - **Properties** — the array contains selected properties of the `ITestData` instance; which properties are emitted is determined by `PropsCode`.

---

### `PropsCode` enum
- **Purpose:** Selects which `ITestData` properties are included when `ArgsCode.Properties` is used or when exporting/displaying test data.  
- **Values:**  
  - **TestCaseName** — include all properties, including `TestCaseName`.  
  - **Expected** — include all properties except `TestCaseName`.  
  - **Returns** — same as `Expected`, but **exclude** the `Expected` property when the instance implements `IReturns`; otherwise include `Expected`.  
  - **Throws** — same as `Expected`, but **exclude** the `Expected` property when the instance implements `IThrows`; otherwise include `Expected`.  
- **Notes:** `PropsCode` governs display/export columns and property selection for flattened parameter arrays; it does not affect `ArgsCode.Instance` behavior.

---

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

## Validators

### `EnumValidator` static class

A compact, consistent runtime validation surface for enum‑based strategy values used by the Conversion Pipeline.

---

#### **Defined\<TEnum> — Runtime enum validation**
- **Purpose:** Ensure an enum value is a defined member of its enum type before it’s used in conversion logic.  
- **Behavior:** Returns the original enum value when valid; otherwise throws a descriptive `InvalidEnumArgumentException`.  
- **Usage:** Call at the start of conversion methods (e.g., `ToArgs`, `ToParams`) to validate `ArgsCode` and `PropsCode` and fail fast with clear diagnostics.  
- **Notes:** Keep validation cheap and side‑effect free; prefer validating caller‑supplied strategy values rather than inferring defaults.

---

#### **GetInvalidEnumArgumentException\<TEnum> — Standardized exception factory**
- **Purpose:** Produce a uniform `InvalidEnumArgumentException` that includes the parameter name, numeric value, and expected enum type.  
- **Behavior:** Constructs the exception with full diagnostic context so callers and logs can identify the invalid input quickly.  
- **Usage:** Used internally by `Defined<TEnum>` and other validation helpers to ensure consistent exception formatting across the codebase.  
- **Notes:** Centralizing exception creation avoids duplicated message formatting and simplifies localization or future changes to diagnostic content.

---

```csharp
namespace CsabaDu.DynamicTestData.Core.Validators;

public static class EnumValidator 
{
    public static TEnum Defined<TEnum>(
        this TEnum enumValue,
        string? paramName)
        where TEnum : struct, Enum
        => Enum.IsDefined(typeof(TEnum), enumValue) ?
            enumValue
            : throw enumValue.GetInvalidEnumArgumentException(paramName);

    public static InvalidEnumArgumentException GetInvalidEnumArgumentException<TEnum>(
        this TEnum enumValue,
        string? paramName)
        where TEnum : struct, Enum
        => new InvalidEnumArgumentException(
            paramName,
            (int)(object)enumValue,
            typeof(TEnum));
}
```

---

[← 📐 Architecture](02-📐-Architecture) | [↑ top](#csabadudynamictestdatacore---types) | [🌍 Project Ecosystem →](04-🌍-Project-Ecosystem)
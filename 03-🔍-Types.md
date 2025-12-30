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

**Készítés alatt**

A címeknek csak a témát kell tartalmazniuk, ez világos. Most már csak el kell készítenem a szükséges leírásokat. Az irányelvek szerint a címek egyszerűek és lényegre törőek legyenek, tehát nem kell túl bonyolítani. Most már csak a feladatot kell végrehajtanom, hogy minden a megfelelő formátumban és röviden készüljön el.
### ArgsCode
- **Purpose:** Controls how a `TestData` instance is represented in the test-data `object[]` used for row generation.  
- **Modes:**  
  - **Instance** — the array contains the complete `ITestData` instance as a single element; `PropsCode` is ignored.  
  - **Properties** — the array contains selected properties of the `ITestData` instance; which properties are emitted is determined by `PropsCode`.

### PropsCode
- **Purpose:** Selects which `ITestData` properties are included when `ArgsCode.Properties` is used or when exporting/displaying test data.  
- **Values:**  
  - **TestCaseName** — include all properties, including `TestCaseName`.  
  - **Expected** — include all properties except `TestCaseName`.  
  - **Returns** — same as `Expected`, but **exclude** the `Expected` property when the instance implements `IReturns`; otherwise include `Expected`.  
  - **Throws** — same as `Expected`, but **exclude** the `Expected` property when the instance implements `IThrows`; otherwise include `Expected`.  
- **Note:** `PropsCode` governs display/export columns and property selection for flattened parameter arrays; it does not affect `ArgsCode.Instance` behavior.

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


---

[← 📐 Architecture](02-📐-Architecture) | [↑ top](#csabadudynamictestdatacore---types) | [🌍 Project Ecosystem →](04-🌍-Project-Ecosystem)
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

- **`ArgsCode`**  
  Controls how arguments are extracted from a TestData instance for row generation. Typical modes include full DTO instance, or a flattened argument array of selected properties of the instance.

- **`PropsCode`**  
  Controls which properties are included when exposing test data (for example, all named properties including TestCaseName ('PropsCode.TestCaseName'), all excluding TestCaseName ('PropsCode.Expected'), or all excluding TestCaseName and Expected property if marker type matches with PropsCode value ('PropsCode.Returns', ('PropsCode.Throws'))).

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
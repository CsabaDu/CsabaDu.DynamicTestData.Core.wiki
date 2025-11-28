# [CsabaDu.DynamicTestData.Core](https://github.com/CsabaDu/CsabaDu.DynamicTestData.Core)  

## **A robust, flexible, extensible, pure .NET framework to facilitate *dynamic data-driven testing*.**
* Test data **conversion**  
* **Type-safe and thread-safe** support for *MSTest*, *NUnit*, *xUnit*, *xUnit.v3*   
* **Modular design**  
* **Portable** data sources  
* Traceable **descriptive display names**  

---
## **Index**

### 📖 [**Introduction**](00-📖-Introduction)
### 🚀 [**Quick Start Guide**](01-🚀-Quick-Start-Guide)  
### 📐 [**Architecture**](02-📐-Architecture)  
### 🔍 [**Types**](03-🔍-Types)
### 🌍 [**Project Ecosystem**](04-🌍-Project-Ecosystem)    
### 📚 [**Sample Codes**](05-📚-Sample-Codes)  





## Overview

The `CsabaDu.DynamicTestData.Core` library provides a comprehensive, type-safe framework for creating and managing dynamic test data in C#. It offers a fluent, extensible API for defining test cases with strong typing and **automatically generates human-readable test names**, making unit testing more traceable, maintainable, expressive, and self-documenting.

---

# CsabaDu.DynamicTestData — Modular Architecture

### **Overview**  

**CsabaDu.DynamicTestData** has been reorganized from a single monolithic package into a set of focused, aligned modules (NuGet packages) while keeping a clean, consistent namespace hierarchy under `CsabaDu.DynamicTestData.*`. Modules are deployable package boundaries; namespaces are logical organization inside those packages. The new layout reduces transitive dependencies, clarifies responsibilities, and makes it easier for developers to adopt only what they need.

See the Segregated Architecture Diagram for a visual overview of module and namespace boundaries and dependencies:

![CsabaDu_DynamicTestData_Segregated_Simplified](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Segregated_Simplified_Full.svg)


### **Modules and contents**

#### **Core Foundation Module (package: `CsabaDu.DynamicTestData.Core`)**  

Foundation layer with essential contract surface, DTOs, stateless encoding helpers and strategy definitions.

##### Namespaces and highlights:  

---
**`CsabaDu.DynamicTestData.Statics`**  

- *Encoding enums for data strategy*:  

  - **ArgsCoce.cs**  
	
	- `ArgsCode` : enum  

  - **PropsCode.cs**  
	
	- `PropsCode` : enum  
 
- *Helper methods*:  

  - **Extensions.cs**  
	
	- `Extensions` : static class

---
**`CsabaDu.DynamicTestData.TestDataTypes.Interfaces`**  

- *Testcase name contract*:  

  - **INamedTestCase.cs**  
	
	- `INamedTestCase` : interface  

- *DTO contracts*:  

  - **ITestData.cs**  
	
	- `ITestData` : interface
	- `ITestData<TResult>` : interface
	- `ITestData<TResult, T1 ... T9>` : interfaces

- *Specialization Markers*:  

  - **IExpected.cs**  
	
	- `IExpected` : interface  

  - **ITestDataReturns.cs**  
	
	- `ITestDataReturns` : interface,  
	- `ITestDataReturns<TStruct>` : interface,  

  - **ITestDataThrows.cs**  
	
	- `ITestDataThrows` : interface,  
	- `ITestDataThrows<TException>` : interface,  

---
**`CsabaDu.DynamicTestData.TestDataTypes`**  

- *DTO record types*:  

  - **TestData.cs**  
	
	- `TestData` : abstract record,
	- `TestData<T1 ... T9>` : records,

  - **TestDataReturns.cs**  
	
	- `TestDataReturns<TStruct>` : abstract record,
	- `TestDataReturns<TStruct, T1 ... T9>` : records,

  - **TestDataThrows.cs**  
	
	- `TestDataThrows<TException>` : abstract record,
	- `TestDataThrows<TException, T1 ... T9>` : records,

- *Factory*:  

  - **TestDataFactory.cs**  
	
	- `TestDataFactory` : static class

---
##### When to use:  

- Implementing framework adapters or conversion strategies that only need contracts and DTOs
- Authoring manual `IEnumerable<object[]>` producers that require extra metadata (display names, expected/throw semantics) without pulling runtime rows/holders
- Keeping a minimal dependency footprint in libraries and tools

##### Dependencies: none
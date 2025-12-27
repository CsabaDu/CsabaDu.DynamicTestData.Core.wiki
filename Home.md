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

---

## Overview

The `CsabaDu.DynamicTestData.Core` library provides a comprehensive, type-safe framework for creating and managing dynamic test data in C#. It offers a fluent, extensible API for defining test cases with strong typing and **automatically generates human-readable test names**, making unit testing more traceable, maintainable, expressive, and self-documenting.

---

## CsabaDu.DynamicTestData — Modular Architecture


**CsabaDu.DynamicTestData** has been reorganized from a single monolithic package into a set of focused, aligned modules (NuGet packages) while keeping a clean, consistent namespace hierarchy under `CsabaDu.DynamicTestData.*`. Modules are deployable package boundaries; namespaces are logical organization inside those packages. The new layout reduces transitive dependencies, clarifies responsibilities, and makes it easier for developers to adopt only what they need.

See the Segregated Architecture Diagram for a visual overview of module and namespace boundaries and dependencies:

![CsabaDu_DynamicTestData_Segregated_Simplified](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Segregated_Simplified_Full.svg)

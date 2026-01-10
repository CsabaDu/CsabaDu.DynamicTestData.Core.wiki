[↑ 📌 Home](Home) | [🚀 Quick Start Guide →](01-🚀-Quick-Start-Guide)

---

# **CsabaDu.DynamicTestData.Core - Introduction**

- [Overview](#overview)  
- [Benefits & Strengths](#benefits--strengths)  
- [Considerations & Trade-offs](#considerations--trade-offs)  
- [Decision Flow: Should You Use *CsabaDu.DynamicTestData*?](#decision-flow-should-you-use-csabadudynamictestdata)

---

## **Overview**

**CsabaDu.DynamicTestData.Core** is the foundational module of the *CsabaDu.DynamicTestData* ecosystem. It brings **type safety, explicit intent, and structural clarity** to data-driven testing in .NET. Its purpose is to solve a long-standing challenge in automated testing: keeping test specifications **consistent, discoverable, and compiler-verified** across diverse frameworks and test suites.

---

At its center is the **`TestData` type system**, which defines three **parallel specializations**, all built on the same contracts:

- **General Scenario** → Uses `string` to express **literal expectations**, such as labels or descriptive outcomes.  
- **Returns Specialization** → Represents **successful outcomes**, constrained to non-nullable value types (`struct`).  
- **Throws Specialization** → Represents **failure outcomes**, constrained to exception types (`Exception`).  

These parallel hierarchies form a **symmetrical, type-safe, self-documenting model**. They make test intent explicit, separate literal expectations from typed outcomes, and provide a consistent structure that scales across simple and complex scenarios alike.

---

At the core is a **layered hierarchy of immutable DTOs**. This hierarchy cleanly separates:

- test data  
- expected outcomes  
- metadata  

The result is a system that enforces compile-time correctness while remaining flexible for runtime adaptation. Developers can express test intent—return values, thrown exceptions, or behavioral assertions—directly in the type system.

---

A standout feature is **intrinsic, self-documenting test case naming**. Each test case automatically generates a human-readable identifier that combines the scenario definition with its data variant, turning opaque parameterized test output into meaningful diagnostics.

Examples:

- **General Scenario:** `Foo does something => Bar behaves as expected`  
- **Returns Specialization:** `Foo aggregates Bar => returns 42`  
- **Throws Specialization:** `Invalid Foo and valid Bar => throws RuntimeTypeException`

This naming system is powered by the framework's **identity and equality semantics**. Every `ITestData` instance implements `INamedTestCase`, giving it a stable identity and a deterministic equality definition. Two test cases are considered the same not by reference, but by their **semantic meaning**—their scenario, inputs, and expected outcome. This enables meaningful deduplication, consistent display names across frameworks, and predictable behavior when large or composite test suites are generated.

---

The module also introduces a **strategy-based conversion system** using `ArgsCode` and `PropsCode`. These strategies give adapters precise control over how test data is materialized—either as full DTO instances or flattened property arrays—without altering the underlying model.

---

A key component of the Core is the **CollectionConverter**, a dual-strategy transformation engine. It serves as the Core's lightweight conversion layer, taking any `ITestData` collection and—depending on the consumer's needs—turning it into either:

- **parameter arrays** (`object?[]`) for direct consumption by test frameworks, or  
- **custom row objects** (`TRow`) for reporting, visualization, or framework-specific adapters.

The converter applies **semantic deduplication** using `INamedTestCase` identity rules and streams results lazily via `yield return`, ensuring efficient processing even for large datasets. Implemented as extension methods on strongly typed `IEnumerable<TTestData>`, it remains fully **framework-agnostic**, easy to use, and naturally integrates with MSTest, NUnit, xUnit, and external systems.


---

All of this is built on a deliberate **four-layer architectural model**:

- **Foundational layer** → Identity, naming, and equality semantics  
- **Core layer** → Universal, non-generic dynamic handling  
- **Pattern layer** → Marker interfaces and constraints for intent discovery and routing  
- **Depth layer** → Parallel generic specializations (general, returns, throws)  

Together, these layers form a cohesive, expressive, and robust foundation for building maintainable, large-scale test suites.

---

## **Benefits & Strengths**

### **Architectural Integrity**
- **Zero-Dependency Core**: Pure .NET Standard, no external dependencies.  
- **Framework-Agnostic**: Integrates cleanly with xUnit, NUnit, and MSTest via dedicated adapters.  
- **Immutable & Thread-Safe**: Built on immutable types for safe reuse and parallel execution.

### **Developer Experience & Productivity**
- **Compile-Time Safety**: Generic constraints prevent mismatched expectations.  
- **Explicit Intent**: Interfaces like `IReturns` and `IThrows` make test purpose unmistakable.  
- **Reduced Boilerplate**: Factories and templates eliminate repetitive setup.  
- **Automatic Traceability**: Descriptive test names link failures directly to their data variant.

### **Superiority to Built-in Mechanisms**
- **More expressive than `TheoryData` / `TestCaseData`**: Captures intent, identity, and strategy.  
- **Beyond `ITheoryDataRow`**: Provides a full hierarchy for generic and non-generic consumption.  
- **Prevents Runtime Surprises**: Catches logic errors at compile time instead of during execution.

### **Enterprise-Grade Extensibility**
- **Separation of Concerns**: DTOs define data; adapters handle framework integration.  
- **Strategy-Based Configuration**: Decouples data definition from representation.  
- **Consistent Patterns**: Uniform API across all test types reduces cognitive load.

---

## **Considerations & Trade-offs**

### **Architectural Complexity**
- **Learning Curve**: The layered type system requires some initial investment.  
- **Abstraction Overhead**: Additional indirection may affect micro-benchmarks (negligible in real tests).

### **Practical Adoption**
- **Best for Structured Codebases**: Ideal for large, long-lived projects with complex logic.  
- **Team Skill Alignment**: Requires comfort with generics, pattern matching, and immutability.  
- **Prototyping Speed**: Inline arrays or tuples may be faster for quick experiments.

### **When Simpler Alternatives May Suffice**
- **Basic Parameterization**: Built-in types like `TheoryData` or `TestCaseData` may be enough.  
- **Rapid Experimentation**: Anonymous types or ad-hoc collections can be quicker.  
- **Minimalist Projects**: Small or short-lived codebases may not need the full structure.

### **Design Philosophy Alignment**
- **Opinionated Structure**: Prefers explicit, compile-time-safe patterns over dynamic flexibility.  
- **Deep C# Integration**: Leverages modern language features; less suited for polyglot environments.

---

## **Decision Flow: Should You Use *CsabaDu.DynamicTestData*?**

![CsabaDu_DynamicTestData_UseWhen_DecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_UseWhen_DecisionFlow.svg)

---

[↑ Top](#csabadudynamictestdatacore---introduction) | [🚀 Quick Start Guide →](01-🚀-Quick-Start-Guide)

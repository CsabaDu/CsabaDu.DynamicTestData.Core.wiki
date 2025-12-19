[↑ 📌 Home](Home) | [🚀 Quick Start Guide →](01-🚀-Quick-Start-Guide) 

---

# CsabaDu.DynamicTestData.Core - Introduction

- [Overview](#Overview)
- [Benefits & Strengths](#Benefits--Strengths)
- [Considerations & Trade-offs](#Considerations--Trade-offs)
- [Decision Flow: Should You Use *CsabaDu.DynamicTestData*?](#Decision-Flow-Should-You-Use-CsabaDuDynamicTestData)  

---

  ## Overview  

The **CsabaDu.DynamicTestData.Core** module is the foundation of the *CsabaDu.DynamicTestData* ecosystem. It brings **type safety, explicit intent, and structural clarity** to data-driven testing in .NET. Its goal is to solve a persistent challenge in modern test automation: keeping test specifications consistent, discoverable, and compiler-verified across diverse frameworks and suites.  

The **`TestData` type system** defines three **parallel depths**, each inheriting from the same contracts:  

- **General Scenario** → Uses `string` to capture **literal positive expectations**, such as descriptive labels or identifiers.  
- **Returns Specialization** → Models **success outcomes** constrained to non-nullable value types (`struct`).  
- **Throws Specialization** → Models **failure outcomes** constrained to exception types (`Exception`).  

Together, these hierarchies form a **symmetrical, type-safe, and self-documenting framework**. They make test intent explicit, separate literal expectations from typed outcomes, and provide a consistent structure that scales across scenarios.  

At the core is a **layered type hierarchy** of immutable Data Transfer Objects (DTOs). This hierarchy separates test data, expected outcomes, and metadata. It enables compile-time validation while remaining flexible for runtime adaptation. Developers can declare test intent - whether expecting a return value, a thrown exception, or a behavioral assertion - directly in the type system.  

A defining feature is **intrinsic, self-documenting test case naming**. Each scenario generates a human-readable identifier that combines the test case definition with a descriptive data variant. This turns opaque parameterized test output into actionable diagnostics.

Examples of auto-generated test case names:  

- **General Scenario:** `Foo does something => Bar behaves as expected`  
- **Returns Specialization:** `Foo aggregates Bar => returns 42`  
- **Throws Specialization:** `Invalid Foo and valid Bar => throws RuntimeTypeException`  

The module also introduces a **strategy-based conversion system** via enums (`ArgsCode`, `PropsCode`). These strategies give adapters fine-grained control over how test data is materialized into framework-compatible rows - either as full DTO instances or flattened property sets - without altering the underlying model.  

All of this rests on a deliberate **four-layer architectural model**:  
- **Base layer** → Foundational contract for for identity and equality handling   
- **Core layer** → Universal, non-generic contract for dynamic handling  
- **Depth layer** → Parallel generic specialization (general, returns, throws)   
- **Pattern layer** → Marker interfaces and generic constraint for intent discovery and routing  

The result is a cohesive, expressive, and robust foundation for building maintainable, large-scale test suites.  

---

## Benefits & Strengths

### **Architectural Integrity**
- **Zero-Dependency Core**: Pure .NET Standard implementation with no external dependencies.
- **Framework-Agnostic Design**: Seamlessly integrates with xUnit, NUnit, and MSTest via dedicated adapters.
- **Immutability & Thread Safety**: Built on C# records, ensuring safe reuse and parallel execution.

### **Developer Experience & Productivity**
- **Compile-Time Safety**: Generic constraints prevent mismatched expectations (e.g., expecting an exception in a return-value test).
- **Explicit Intent Signaling**: Specialized interfaces (`IReturns`, `IThrows`) make test purpose unambiguous.
- **Reduced Boilerplate**: Centralized factory and template methods eliminate repetitive test data construction code.
- **Automated Traceability**: Descriptive test names are generated intrinsically, linking failures directly to their data variant.

### **Superiority to Built-in Mechanisms**
- **More Expressive than `TheoryData`/`TestCaseData`**: Richer model capturing intent, identity, and strategy.
- **Structured beyond `ITheoryDataRow`**: Provides a full hierarchy for both generic and non-generic consumption.
- **Prevents Runtime Surprises**: Catches logic errors during compilation that typical row-based approaches miss.

### **Enterprise-Grade Extensibility**
- **Clean Separation of Concerns**: DTOs carry data; adapters handle framework integration.
- **Strategy-Based Configuration**: Decouples data definition from its representation in test reports.
- **Consistent Patterns**: Uniform API across all test types and parameter counts reduces cognitive load.

---

## Considerations & Trade-offs

### **Architectural Complexity**
- **Learning Curve**: The advanced type system and layered model require initial investment to master.
- **Abstraction Overhead**: Multiple layers of indirection may impact object creation performance in micro-benchmarks (typically negligible in real-world testing contexts).

### **Practical Adoption**
- **Best for Structured Codebases**: Optimal for large, long-lived projects with complex domain logic; may be over-engineered for simple or throw-away tests.
- **Team Skill Alignment**: Requires familiarity with advanced C# features (generics, pattern matching, immutable collections).
- **Prototyping Speed**: Less fluid than inline arrays or tuples for quick, exploratory testing.

### **When Simpler Alternatives May Suffice**
- **Basic Parameterization**: For straightforward, stable test cases, built-in types like `TheoryData` or `TestCaseData` are sufficient.
- **Rapid Experimentation**: Manual collections or anonymous types can be faster for one-off validation.
- **Minimalist Contexts**: Projects with very simple testing needs may not require the full structural benefits.

### **Design Philosophy Alignment**
- **Opinionated Structure**: Favors explicit, compile-time-safe patterns over dynamic flexibility.
- **Tight C# Integration**: Leverages the latest language features; less applicable to polyglot environments.

---

## Decision Flow: Should You Use *CsabaDu.DynamicTestData*?

![CsabaDu_DynamicTestData_UseWhen](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_UseWhen.svg)  

---

[↑ Top](#CsabaDuDynamicTestDataCore---Introduction) | [🚀 Quick Start Guide →](01-🚀-Quick-Start-Guide) 
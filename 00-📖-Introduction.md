## Overview

The **CsabaDu.DynamicTestData.Core** module is the foundation of the *CsabaDu.DynamicTestData* ecosystem, engineered to bring **type safety, explicit intent, and structural clarity** to data‑driven testing in .NET. It addresses a persistent challenge in modern test automation: maintaining consistent, discoverable, and compiler‑verified test specifications across diverse frameworks and test suites.

The **TestData system** defines three **parallel depths**, each inheriting from the generic `ITestData<TResult, T1..T9>` contracts:  

- **General Scenario** → Uses `TResult = string` to represent **literal positive expectations**, such as descriptive labels or identifiers.
- **Returns Specialization** → Models **success outcomes** constrained to value types (`struct`).
- **Throws Specialization** → Models **failure outcomes** constrained to exception types (`Exception`).

Together, these three hierarchies form a **symmetrical, type-safe, and self-documenting framework** for data-driven testing. They make test intent explicit, separate literal expectations from typed outcomes, and provide a consistent structure that scales across scenarios.  

At its heart is a **layered type hierarchy** of immutable Data Transfer Objects (DTOs). This hierarchy cleanly separates test data, expected outcomes, and metadata, enabling compile‑time validation while retaining the flexibility needed for runtime adaptation. Developers can declaratively specify test intent—whether a test expects a return value, a thrown exception, or a behavioral assertion—directly within the type system.

A defining feature is its **intrinsic, self‑documenting test case naming**. Each test scenario automatically generates a human‑readable, traceable identifier that combines the test method with a descriptive data variant, turning opaque parameterized test output into immediately actionable diagnostics.

The module further introduces a **strategy‑based conversion system** via dedicated enums (`ArgsCode`, `PropsCode`). These strategies give adapters fine‑grained control over how test data is materialized into framework‑compatible rows—whether as full DTO instances or as flattened property sets—without altering the underlying model.

This is all built upon a deliberate **four‑layer architectural model** that balances abstraction with concrete usability:
- **Core layer**: Universal, non‑generic contracts for dynamic handling
- **Depth layer**: Vertical specialization (general, returns, throws)
- **Breadth layer**: Consistent generic interfaces across parameter counts
- **Pattern layer**: Marker interfaces for intent discovery and routing

The result is a cohesive, expressive, and robust foundation for building maintainable, large‑scale test suites.

---

## ✅ Benefits & Strengths

**Architectural Integrity**
- **Zero‑Dependency Core**: Pure .NET Standard implementation with no external dependencies.
- **Framework‑Agnostic Design**: Seamlessly integrates with xUnit, NUnit, and MSTest via dedicated adapters.
- **Immutability & Thread Safety**: Built on C# records, ensuring safe reuse and parallel execution.

**Developer Experience & Productivity**
- **Compile‑Time Safety**: Generic constraints prevent mismatched expectations (e.g., expecting an exception in a return‑value test).
- **Explicit Intent Signaling**: Specialized interfaces (`ITestDataReturns`, `ITestDataThrows`) make test purpose unambiguous.
- **Reduced Boilerplate**: Centralized factory and template methods eliminate repetitive test data construction code.
- **Automated Traceability**: Descriptive test names are generated intrinsically, linking failures directly to their data variant.

**Superiority to Built‑in Mechanisms**
- **More Expressive than `TheoryData`/`TestCaseData`**: Richer model capturing intent, identity, and strategy.
- **Structured beyond `ITheoryDataRow`**: Provides a full hierarchy for both generic and non‑generic consumption.
- **Prevents Runtime Surprises**: Catches logic errors during compilation that typical row‑based approaches miss.

**Enterprise‑Grade Extensibility**
- **Clean Separation of Concerns**: DTOs carry data; adapters handle framework integration.
- **Strategy‑Based Configuration**: Decouples data definition from its representation in test reports.
- **Consistent Patterns**: Uniform API across all test types and parameter counts reduces cognitive load.

---

## ⚠️ Considerations & Trade-offs

**Architectural Complexity**
- **Learning Curve**: The advanced type system and layered model require initial investment to master.
- **Abstraction Overhead**: Multiple layers of indirection may impact object creation performance in micro‑benchmarks (typically negligible in real‑world testing contexts).

**Practical Adoption**
- **Best for Structured Codebases**: Optimal for large, long‑lived projects with complex domain logic; may be over‑engineered for simple or throw‑away tests.
- **Team Skill Alignment**: Requires familiarity with advanced C# features (generics, pattern matching, immutable collections).
- **Prototyping Speed**: Less fluid than inline arrays or tuples for quick, exploratory testing.

**When Simpler Alternatives May Suffice**
- **Basic Parameterization**: For straightforward, stable test cases, built‑in types like `TheoryData` or `TestCaseData` are sufficient.
- **Rapid Experimentation**: Manual collections or anonymous types can be faster for one‑off validation.
- **Minimalist Contexts**: Projects with very simple testing needs may not require the full structural benefits.

**Design Philosophy Alignment**
- **Opinionated Structure**: Favors explicit, compile‑time‑safe patterns over dynamic flexibility.
- **Tight C# Integration**: Leverages the latest language features; less applicable to polyglot environments.

---

## ❔ **Decision Flow: Should You Use *CsabaDu.DynamicTestData*?**

![CsabaDu_DynamicTestData_UseWhen](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_UseWhen.svg)  
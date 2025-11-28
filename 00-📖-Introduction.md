## Introduction

The **CsabaDu.DynamicTestData.Core** module is the foundation of the DynamicTestData ecosystem, designed to bring **type safety, clarity, and maintainability** to data‑driven testing in .NET. It solves a recurring challenge in modern test frameworks: keeping test inputs, expected outcomes, and exception scenarios consistent and discoverable across diverse test suites.

At its center is a **type hierarchy** based on the Data Transfer Object (DTO) pattern. This hierarchy transports test‑case information across framework layers while ensuring compile‑time safety and runtime flexibility. Developers can explicitly express test intent—whether a test validates a successful return value, expects a specific exception, or confirms correct construction with valid parameters.

A standout feature is the **automatic test case naming system**, which generates descriptive, human‑readable names for each scenario. These names combine the test method with its data variant, eliminating ambiguity in parameterized test output and making failures immediately traceable.

The module also introduces **strategy enums** that define how test data is represented in generated rows. Strategies determine whether rows expose full test data instances or selected properties, giving developers flexibility without sacrificing type safety. These enums are **thread‑safe by design**, implemented with the **Memento pattern** and **AsyncLocal** storage to guarantee consistent behavior in parallel test runs while preserving isolation.

The architecture is organized into a **four‑layer inheritance model** that balances abstraction and usability:
- **Core interfaces** for universal access across all test types  
- **Marker interfaces** for intent discovery and pattern matching  
- **Concrete implementations** for type‑safe operations with full context  
- **Generic constraints** for compile‑time validation of expectations  

Together, these layers deliver a system that is expressive, extensible, and robust for enterprise‑scale testing.

---

### ✅ Benefits & Strengths

**Zero‑Dependency Core**
- Self‑contained, no external dependencies  
- Framework‑agnostic, integrates with xUnit, NUnit, MSTest  
- Pure .NET implementation leveraging modern C# features  

**Architectural Advantages**
- Type‑safe test composition with compile‑time validation  
- Explicit intent signaling via specialized interfaces (standard, returns, throws)  
- Structured hierarchy enabling both broad access and specific operations  
- Automatic traceability with descriptive test names  
- Thread‑safe configuration for parallel execution  

**Superior to Built‑in Types**
- More expressive than xUnit’s `TheoryData`  
- Richer hierarchy than `ITheoryDataRow`  
- More structured than NUnit’s `TestCaseData`  
- Compile‑time safety prevents common runtime mismatches  

**Developer Experience**
- Reduced boilerplate through programmatic test data generation  
- Consistent patterns across test types and frameworks  
- Clear differentiation of test expectations  
- Seamless transport across architectural layers  

---

### ⚠️ Limitations & Considerations

**Architectural Complexity**
- Steeper learning curve due to advanced type systems and patterns  
- Object creation overhead from multiple abstraction layers  
- Larger memory footprint compared to simple collections  

**Practical Constraints**
- Risk of over‑engineering for simple test cases  
- Requires team familiarity with generics and interface inheritance  
- Less suited for rapid prototyping or ad‑hoc scenarios  

**Use Case Specificity**
- Optimized for enterprise‑scale testing, not small projects  
- Structured approach less flexible than ad‑hoc test data creation  
- Tightly coupled with C# type system  

**When Simpler Alternatives Suffice**
- `TheoryData` for basic xUnit parameterized tests  
- `ITheoryDataRow` for simple row iteration  
- `TestCaseData` for straightforward NUnit scenarios  
- Manual collections for quick, experimental tests  

---


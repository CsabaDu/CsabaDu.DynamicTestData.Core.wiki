[← 🚀 Quick Start Guide](01-🚀-Quick-Start-Guide) | [↑ 📌 Home](Home) | [🔍 Types →](03-🔍-Types)

---

# CsabaDu.DynamicTestData.Core - Architecture

- [**Overview**](#Overview)  
- [**Core Architectural Principles**](#core-architectural-principles)  
  - [Core Test Data Concepts](#Core-Test-Data-Concepts)  
  - [Type Naming Conventions](#Type-Naming-Conventions)  
  - [Interface Segregation](#Interface-Segregation)  
  - [Core Architectural Layers](#core-architectural-layers)  
- [**Four-layered TestData DTO**](#four-layered-testdata-dto)  
  - [1. Identity Layer](#1-identity-layer)  
  - [2. Test Data Core Layer](#2-test-data-core-layer)  
  - [3. Expected Outcome Pattern Markers](#3-expected-outcome-pattern-markers)  
  - [4. Test Data Specialization Layer](#4-test-data-specialization-layer)  
  - [TestData sublayers](#testdata-sublayers)
- [**Utility Layers**](#utility-layers)  
  - [5. Factory Layer](#5-factory-layer)
  - [6. Strategy Layer](#6-strategy-layer)
  - [7. Conversion Pipeline](#7-conversion-pipeline)
- [**Multi-Functional Test Case Naming**](#multi-functional-test-case-naming)
  - [Test Case Name Construction](#test-case-name-construction)
  - [Test Case Deduplication Mechanism](#test-case-deduplication-mechanism)
  - [Dynamic Display Name Creation Support](#dynamic-display-name-creation-support)
- [**Template Methods**](#template-methods)
  - [`object?[] TestData.ToArgs(ArgsCode)`](#object-testdatatoargsargscode)
  - [`object?[] ITestData.ToParams(ArgsCode, PropsCode)`](#object-itestdatatoparamsargscode-propscode)
  - [`string ITestData.GetResult()`](#string-itestdatagetresult)
  - [`Func<TTestData, TRow>)`](#functtestdata-trow)
- [**Test Data Row Strategies**](#test-data-row-strategies)
  - [Typed `TTestData` Passed Directly](#typed-ttestdata-passed-directly)
  - [Flattened `object?[]`](#flattened-object)
  - [`object[] { TTestData }`](#object--ttestdata-)
  - [Framework-Specific Data Types](#framework-specific-data-types)
  - [Choosing the Right Strategy](#choosing-the-right-strategy)
- [**Summary**](#summary)  

---

## Overview

**CsabaDu.DynamicTestData.Core** is the foundational module that defines the type system, contracts, and DTOs used to represent test cases across the **CsabaDu.DynamicTestData** ecosystem. Its goals are to make test intent explicit, preserve compile-time safety, enable predictable runtime behavior, and produce traceable, human-readable test case names for deterministic test discovery and diagnostics.  

The Core module is deliberately free of test-framework dependencies. This framework provides a structured, immutable, and framework-agnostic foundation for generating and managing test data in parameterized testing. It models test cases as **intent-bearing DTOs**, defines a **semantic identity model**, and includes a **conversion pipeline** that transforms `TestData` into executable rows for xUnit, NUnit, MSTest, or custom test frameworks.  

---

## Core Architectural Principles

### Core Test Data Concepts

The Core module models test cases as immutable, intent-bearing DTOs. It focuses on correctness, clarity, and extensibility. Key concepts:

- **Identity and Equality**  
  Every test case exposes a stable, human-readable identity and implements semantic equality to support deduplication, grouping, and consistent behavior across all specialization families.  

- **Intent Signaling**  
  Interfaces explicitly indicate whether a test expects a return value, an exception, or a standard assertion, enabling adapters and runners to route handling appropriately.  

- **Type Safety**  
  Generic interfaces and concrete immutable classes enforce compile-time validation of payloads, argument structures, and expected outcomes.  

- **Traceability**  
  Built-in display name generation links each test method and its data variant to a descriptive, human-readable label that appears directly in test output.  

- **Separation of Concerns**  
  `TestData` DTOs carry only data and metadata; all behavioral logic and framework integration are delegated to adapters and higher-level packages.  

- **Strategy**  
  A dedicated configuration surface (`ArgsCode`, `PropsCode`) governs how `TestData` is materialized when converted into framework-compatible rows.  

- **Thread Safety**  
  All `TestData` types are immutable, and semantic deduplication relies solely on stable identity rather than object reference, ensuring deterministic behavior in concurrent and asynchronous environments.  

- **Conversion Pipeline**  
  A consistent, framework-agnostic mechanism for transforming immutable `TestData` instances into executable data rows.  

---

### Type Naming Conventions

**The project uses consistent generic type parameter names** with specific semantic meaning: 

| Type Parameter | Constraint | Usage Context | Purpose |
|---------------|------------|---------------|---------|
| **`TResult`** | `where TResult : notnull` | All generic `IExpected` extension | Represents a non-nullable type used as the expected test result or its description |
| **`TStruct`** | `where TStruct : struct` | Methods and types ending with `Returns` | Represents a non-nullable `ValueType` (primitive, enum, or custom struct) expected as the test return value  |
| **`TException`** | `where TException : Exception` | Methods and types ending with `Throws` | Represents the compile type of the expected `Exception` to be thrown |
| **`T1`-`T9`** | *(none)* | `ITestData` concrete implementations and test data generation | General purpose test parameters of any type |
| **`TTestData`** | `where TTestData : notnull, ITestData` | Static `TestData` converters | Type-safe handling of `ITestData` concrete implementations |

**Key characteristics**:  
- **`TResult`** - used by all generic `IExpected` extensions for describing expected outcomes  
- **`TStruct`** - reserved exclusively for value-return scenarios, ensuring compile-time enforcement of non-nullable `ValueType` results  
- **`TException`** - appears only in exception testing contexts  
- **Consistent suffix rules**: 
  - `Returns` → Always uses `TStruct` to denote value-returning test cases  
  - `Throws` → Always uses `TException` to denote exception-expecting test cases  

---


### Interface Segregation
The architecture follows the **Interface Segregation Principle**: small, focused interfaces that expose only the members required by their consumer. This reduces coupling and supports multiple access patterns:

- **Universal contracts** via a non-generic base interface for dynamic scenarios.  

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces.svg)  

- **Marker interfaces** to enable intent discovery without adding members.
- **Specialized generic contracts** for enforcing `Expected` property constraint.  

![CsabaDu_DynamicTestData_TestDataTypes_Interfaces_IExpected](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataTypes_Interfaces_IExpected.svg)  

---

### Core Architectural Layers

The architecture is organized into seven cohesive layers. Each layer has a single responsibility and minimal coupling.  

![CsabaDu_DynamicTestData_CoreLayers](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_CoreLayers.svg)  

---

- **Four-layered TestData DTO**  
1. **Identity Layer**  
2. **Test Data Core Layer**  
3. **Expected Outcome Pattern Markers**  
4. **Test Data Specialization Layer**  

---

- **Utility Layers**  
5. **Factory Layer**  
6. **Strategy Layer**  
7. **Conversion Pipeline**  

---

## Four-layered TestData DTO

The **TestData type system** forms a coherent four-layer architecture.  

![CsabaDu_DynamicTestData_4TestDataLayers](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_4TestDataLayers.svg) 

This layered DTO design enables type-safe test-data composition while preserving an intuitive, discoverable hierarchy. Each concrete test-data instance can be accessed through one of four progressively specialized entry points:

- **`INamedTestCase`** - the foundational interface used for semantic identification, equality, and deduplication  
- **`ITestData`** - the non-generic core interface for reflection-based or dynamically typed handling  
- **`IExpected`, `IReturns`, and `IThrows`** - specialization markers that expose the semantic category of the expected outcome  
- **The concrete generic type** - the fully typed representation used for compile-time safety and strongly typed operations

![CsabaDu_DynamicTestData_4LayeredTestData](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_4LayeredTestData.svg)  

---

### 1. Identity Layer
  Defines how test cases identify themselves, compare for equality, and appear in test output.  

![CsabaDu_DynamicTestData_TestData_Base](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Base.svg)  

`INamedTestCase` is the the foundational contract for test data objects and their wrappers. It binds identity and presentation together, guaranteeing uniform naming and comparability across test frameworks.  

---

- **`INamedTestCase`**  
  - Provides a stable, human-readable identity  
  - Enables semantic deduplication  
  - Supports display name generation for test runners  

- **`NamedTestCase`**  
  - Implements sealed equality and hashing based solely on `TestCaseName` for predictable identity.  
  - Exposes a canonical static comparer (`NamedTestCase.Comparer`) that enforces ordinal, deterministic equality and hashing by `TestCaseName`, making it the recommended comparer for `HashSet`/`Dictionary` deduplication.  
  - Provides consistent `ToString()` and display-name formatting for test discovery and readable output.  
  - Serves as the identity backbone for all `TestData` types, ensuring uniform deduplication and stable test names across the framework.

---

**Architectural significance:**  
  This layer ensures deterministic behavior, stable grouping, and predictable deduplication across all `TestData` families.

---

### 2. Test Data Core Layer
  Defines the primary contract for representing test cases and converting them into parameter arrays.  

![CsabaDu_DynamicTestData_TestData_Core](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Core.svg)  

`ITestData` is the universal entry point for adapters that need non-generic access while preserving identity and test case name semantics.

---

- **`ITestData`**  
  - Separates scenario definition from expected outcome  
  - Defines conversion into parameter arrays  
  - Forms the foundation for the conversion pipeline  

- **`TestData`**  
  - Abstract, framework-agnostic base that captures a test scenario's identity and argument shape without tying to expected-outcome generics.  
  - Exposes `TestCaseName` (or IdentityKey), a canonical `object?[] ToParams()` conversion, and lightweight metadata used by the Conversion Pipeline.  
  - Implements the non-generic `ITestData` so adapters and the pipeline can consume any concrete variant uniformly; concrete subclasses may also implement `IExpected`/`IReturns`/`IThrows`.    

---

**Architectural significance:**  
  This layer models test cases as immutable DTOs with clear semantics and no behavioral logic.

---

### 3. Expected Outcome Pattern Markers
  A set of interfaces that describe the *intent* of a test case. This layer is split into **two cohesive sublayers** so the architecture cleanly separates runtime, polymorphic handling from compile-time, type-level constraints.

---

#### a. Non-generic Marker Interfaces
  Lightweight, polymorphic contracts used by pipelines and adapters for runtime intent discrimination  

![v2_TestDataTypes_Markers](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers.svg)  

---

- **`IExpected`** - a common marker for expectation-bearing test data.
- **`IReturns`** - marker for value outcomes, inherits `IExpected`.
- **`IThrows`** - marker for exception outcomes, inherits `IExpected`.

---

The specialized test data types can be accessed through the `IExpected` interface, and through the inherited corresponding `IReturns` and `IThrows` marker interfaces. This enables pattern matching. Type Discrimination Flow:

![CsabaDu_DynamicTestData_TestData_Choice](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Choice.svg)  

---

#### b. Generic and Constrained Markers
  Provide compile-time guarantees and typed access for specializations and factories.  

![v2_TestDataTypes_Markers_Generic](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Markers_Generic.svg)  

- Characteristics:  
  - **Strong typing:** enables safe, efficient access to expected values in specialized test data types.  
  - **Constrained:** use `notnull`, `struct`, or `Exception` constraints where appropriate.  
  - **Composable:** implementations also satisfy the non-generic markers for adapter compatibility. 

---

- **`IExpected<TResult> where TResult : notnull`** - typed `Expected` property plus inherited non-generic behavior.  
- **`IReturns<TStruct> where TStruct : struct`** - typed returns marker.  
- **`IThrows<TException> where TException : Exception`** - typed throws marker.  
- **`TestDataExpected<TResult>`** - Abstract base that centralizes typed expectation behavior for concrete test-data types and implements `IExpected<TResult>` (and the non-generic `IExpected`) to provide a single, consistent surface for adapters and specializations.  
  - Expose typed expectation via a read-only `TResult Expected` property.  
  - Implement non-generic contract by returning the typed value from `object GetExpected()` and providing a `ResultPrefix` for display/formatting.  
  - Provide shared validation and normalization for expected values (null checks, invariants required by `TResult` constraints).  

---

### 4. Test Data Specialization Layer
  A family of immutable concrete DTO types that encapsulate identity, arguments, and expected outcomes, with symmetric progressive vertical specialization via generic type parameters - ranging from single-parameter to nine-parameter variants - and dedicated branches for return-value and exception expectations. 

![CsabaDu_DynamicTestData_TestData_Depth](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Depth.svg)  

---

### TestData sublayers

The TestData system has two parallel sublayers: the **general scenario depth**, which models arity and argument composition across a family of immutable test-data types, and the **intentional specialization depth**, which models expected-outcome semantics (`Returns` vs `Throws`) and typed expectations. All variants derive from the non-generic `TestData` base and are immutable; the general depth defines input shape and cardinality, while the specialization depth encodes outcome intent and compile-time guarantees.

---

**TestData Depths Comparison**

| Depth | Purpose | `TResult` Type | Contracts / Concrete Types | Notes |
|---|---|---:|---|---|
| **General** | Describe inputs and human-readable expectation | `string` | `ITestData` → `TestData<T1..T9>` | Immutable; used for labels/identifiers; no outcome prefix. |
| **Returns** | Success scenarios (value outcomes) | `struct` | `ITestData`, `IReturns<out TStruct>` → `TestDataReturns<TStruct, T1..T9>` | Immutable; outcome prefix `"returns"`; constrained to value types. |
| **Throws** | Failure scenarios (exception outcomes) | `Exception` | `ITestData`, `IThrows<out TException>` → `TestDataThrows<TException, T1..T9>` | Immutable; outcome prefix `"throws"`; constrained to exception types. |

---

#### a. General Scenario Depth   

The **general scenario hierarchy** defines test data types for general-purpose cases. Here, expected result is `string`, representing a **literal expectation of positive behavior** (e.g., descriptive labels or identifiers). Concrete types (`TestData<T1...T9>`) model test cases with up to nine typed arguments, while the expected result is expressed as a string.  

![CsabaDu_DynamicTestData_TestData_GeneralScenario](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_GeneralScenario.svg)  

- **`TestData<...>`**  
  - Implements the `definition => result` naming pattern  
  - Supports up to 9 strongly-typed arguments  
  - Provides the base behavior for all specialization families  

---

#### b. Outcome-Specific Specialization Depth

The **specialization hierarchy** runs parallel to the general scenario depth and explicitly separates **success** (`Returns`) from **failure** (`Throws`) semantics. Success variants are constrained to value types (`struct`) and expose `IReturns<out TStruct>`, while failure variants are constrained to exception types (`Exception`) and expose `IThrows<out TException>`; both contract families extend the non-generic `IExpected` marker. An abstract base (`TestDataExpected<TResult>`) provides the typed `Expected` surface and shared behavior, and concrete, immutable implementations (`TestDataReturns<TStruct, T1...T9>`, `TestDataThrows<TException, T1...T9>`) scale these abstractions to support up to nine input arguments. This design preserves compile-time guarantees for typed expectations while remaining interoperable with the non-generic adapter and conversion pipeline.  

![CsabaDu_DynamicTestData_TestData_Specialization](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestData_Specialization.svg)  



- **`TestDataReturns<TStruct, ...>`**  
  - Represents tests expecting a value  
  - Produces `definition => returns {value}` in the naming model  
  - Implements `IReturns<TStruct>`  

- **`TestDataThrows<TException, ...>`**  
  - Represents tests expecting an exception  
  - Produces `definition => throws {exception}`  
  - Implements `IThrows<TException>`  

---

**Architectural significance:**  
  Parallel progressive vertical specialization through generic type parameters.  

---

## Utility Layers

### 5. Factory Layer
  A discoverable, consistent API for creating TestData instances. This static utility class provides a unified, type-safe API for constructing the hierarchical DTOs.  

![CsabaDu_DynamicTestData_TestDataFactory_Association](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_TestDataFactory_Association.svg)  

- **`TestDataFactory`**
  - Simplifies construction of all `TestData` types
  - Ensures consistent naming and initialization
  - Reduces verbosity in test code

---

**Architectural significance:**  
  This is the centralized ergonomic entry point for all test data types within the Core module. The factory acts as the architectural gatekeeper between test case definition and concrete instantiation.  

---

### 6. Strategy Layer
  Controls how TestData is materialized into test framework parameters.  

![CsabaDu_DynamicTestData_Strategy_Association](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_Strategy_Association.svg)  

- **`ArgsCode`**  
  - Controls how arguments are extracted from a TestData instance for row generation.  
    - `Instance` - pass the `TestData` instance itself  
    - `Properties` - pass individual properties of the `TestData` instance  

- **`PropsCode`**  
  - Selects which `ITestData` properties are emitted into flattened parameter arrays and controls columns used for display/export.  
  - Enables fine-grained control over test method signature  when `ArgsCode.Properties` is used.  
    - `TestCaseName` - d*Default.* Include all properties, including `TestCaseName`.  
    - `Expected` - Include all properties except `TestCaseName`. This is the most common choice for input+expected rows.  
    - `Returns` - Exclude `TestCaseName`; also exclude the `Expected` property when the instance implements `TestDataReturns`/`IReturns`.  
    - `Throws` - Exclude `TestCaseName`; also exclude the `Expected` property when the instance implements `TestDataThrows`/`IThrows`.  
  - `PropsCode` only affects property selection for flattened arrays and exports; it is ignored when `ArgsCode.Instance` is used.

- **`EnumValidator`**
  - Enforces strict validation of enumeration values  
  - Centralizes exception creation  

---

**Architectural significance:**  
  This layer forms the configuration surface for the conversion pipeline.  

---

### 7. Conversion Pipeline
  Transforms TestData collections into framework-compatible rows with semantic deduplication.  

The Conversion Pipeline is a critical component of the architecture, acting as a deterministic, pluggable adapter boundary. It transforms immutable DTOs into framework-specific test cases, ensuring flexibility and consistency. The pipeline supports essential features like **deduplication**, **formatting**, **identity**, and **comparers**. It ensures seamless integration and transformation of data across different frameworks, making the system adaptable and robust.  

![CsabaDu_DynamicTestData_ConversionPipeline_Association](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_ConversionPipeline_Association.svg)  

- **`CollectionConverter`**  
  - Converts TestData into `object?[]` rows  
  - Supports custom row types via generic converters  
  - Deduplicates based on semantic identity  
  - Streams results lazily for efficiency  

---

**Architectural significance:**  
  This is the operational engine of the Core module - lazy, deterministic, framework-agnostic, and safe for parallel test discovery.  

---

## Multi-Functional Test Case Naming

### Test Case Name Construction

`TestDataBase` provides a unified, allocation-efficient mechanism for constructing the final `TestCaseName` string that appears in test runners and diagnostic output. The name is built from two independently computed components-`GetDefinition()` and `GetResult()`-joined by a fixed separator (`" => "`). To avoid repeated string concatenation and unnecessary allocations, the class uses a cached, lazily initialized value backed by `LazyInitializer.EnsureInitialized`. This ensures that the name is computed exactly once per instance, even under concurrent access.

---

```csharp
public abstract class TestDataBase(string definition) : NamedTestCase, ITestData
{
    private readonly string _definition = definition;
    private const string DefinitionString = "definition";
    private const string Separator = " => ";
    private string? _cachedTestCaseName;

    public override sealed string TestCaseName
    => LazyInitializer.EnsureInitialized(
        ref _cachedTestCaseName,
        CreateTestCaseName);

    public string GetDefinition()
    => GetOrSubstitute(_definition, DefinitionString);

    public abstract string GetResult();
   
    protected static string GetOrSubstitute(string? value, string substitute)
    => string.IsNullOrEmpty(value) ?
        substitute
        : value;

    private string CreateTestCaseName()
    {
        var definition = GetDefinition();
        var result = GetResult();
        var totalLength =
            definition.Length +
            Separator.Length +
            result.Length;

        return string.Create(
            totalLength,
            (definition, Separator, result),
            static (span, state) =>
            {
                var (d, s, r) = state;

                var index = 0;
                copy(d, span, index);

                index = d.Length;
                copy(s, span, index);

                index += s.Length;
                copy(r, span, index);
            });

        // Local method
        static void copy(string part, Span<char> span, int index)
        => part.AsSpan().CopyTo(span[index..]);
    }

    // Other members here
}
```

---

The actual construction is performed by `CreateTestCaseName()`, which precomputes the exact character count and uses `string.Create` to fill the target buffer in a single pass. Each segment (definition, separator, result) is copied directly into the final span without intermediate strings, producing a compact and predictable output such as:

```
definition => result
```

Both the definition and result strings participate in the framework's substitution pipeline: if either is missing or empty, `GetOrSubstitute` replaces it with a descriptive fallback label (e.g., `"definition"` or `"result"`). This guarantees that every test case has a meaningful, human-readable name, even when the underlying data is incomplete or intentionally omitted.

The result is a naming system that is fast, deterministic, and expressive-one that scales cleanly across all `TestData` specializations while preserving the clarity and intent of each test case.

---

### Test Case Deduplication Mechanism
  The pipeline's deduplication is identity-oriented name-based equality via `NamedTestCase.Comparer`, which compares `TestCaseName` strings; `NamedTestCase` seals equality, hashing, and `ToString()` to ensure stable, deterministic keys for pre-conversion deduplication.  

```csharp
public abstract class NamedTestCase : INamedTestCase
{
    public abstract string TestCaseName { get; }

    public static IEqualityComparer<INamedTestCase> Comparer { get; } =
        new NamedTestCaseEqualityComparer();

    private sealed class NamedTestCaseEqualityComparer
    : IEqualityComparer<INamedTestCase>
    {
        public bool Equals(INamedTestCase? x, INamedTestCase? y)
        {
            if (ReferenceEquals(x, y)) return true;

            if (x is null || y is null) return false;

            return StringComparer.Ordinal.Equals(
                x.TestCaseName,
                y.TestCaseName);
        }

        public int GetHashCode(INamedTestCase obj)
        => StringComparer.Ordinal.GetHashCode(obj.TestCaseName);
    }

    public bool ContainedBy(IEnumerable<INamedTestCase>? namedTestCases)
    => namedTestCases?.Any(Equals) == true;

    public bool Equals(INamedTestCase? other)
    => Comparer.Equals(this, other);

    public override sealed bool Equals(object? obj)
    => Equals(obj as INamedTestCase);

    public override sealed int GetHashCode()
    => Comparer.GetHashCode(this);

   // Other members here
}
```

---

**Key behaviors**  
- **Canonical comparer:** `NamedTestCase` exposes a static `Comparer` implementing `IEqualityComparer<INamedTestCase>` that compares test cases by **ordinal string equality of `TestCaseName`** and computes hash codes from that name.  
  - **Implication:** when the pipeline uses this comparer, deduplication is *name-based* and deterministic across runs.

- **Sealed equality surface:** `NamedTestCase` seals `Equals(object)`, `Equals(INamedTestCase)`, and `GetHashCode()` to delegate to the `Comparer`, and overrides `ToString()` to return `TestCaseName`.  
  - **Implication:** instances of `NamedTestCase` (and subclasses that follow the pattern) provide stable identity and string representation without relying on instance identity or mutable fields.

- **Containment helper:** `ContainedBy(IEnumerable<INamedTestCase>?)` checks membership using the same equality semantics (`Any(Equals)`), making membership tests consistent with deduplication logic.

---

**How the pipeline should apply this core**  
- **Pre-conversion deduplication:** Run deduplication before any mapping or row construction, using the most specific comparer available. If `TTestData` implements `INamedTestCase` and the pipeline is configured to use name semantics, use `NamedTestCase.Comparer` to deduplicate by `TestCaseName`.  
- **Default vs custom semantics:** Default behavior may remain instance-identity or a supplied comparer; prefer `NamedTestCase.Comparer` when logical identity is the test case name to avoid surprising duplicates or misses.

---

**Performance and correctness notes**  
- **Hash stability:** `GetHashCode()` delegates to `StringComparer.Ordinal.GetHashCode(TestCaseName)`, which is fast and stable; use it for hash-based sets to avoid heavy allocations.  
- **Ordering:** Deduplication should preserve the first occurrence and drop later duplicates to maintain test ordering semantics; use an ordered set keyed by the chosen comparer.  
- **Validation:** Validate that `TestCaseName` is non-null/non-empty when name-based deduplication is enabled; otherwise fall back to instance identity or a supplied comparer.

---

### Dynamic Display Name Creation Support

**Purpose** - Consistent, built-in generation of human-readable test names from `TestData` for runners and reports.

```csharp
public abstract class NamedTestCase : INamedTestCase
{
    public abstract string TestCaseName { get; }

    public string? GetDisplayName(string? testMethodName)
    => CreateDisplayName(testMethodName, TestCaseName);

    public override sealed string ToString()
    => TestCaseName;

    public static string? CreateDisplayName(string? testMethodName, params object?[]? args)
    {
        if (string.IsNullOrEmpty(testMethodName)) return null;

        var testCaseName = args?.FirstOrDefault();
        var argToString = testCaseName?.ToString();

        if (string.IsNullOrEmpty(argToString)) return null;

        return $"{testMethodName}(testData: {testCaseName})";
    }

   // Other members here
}
```

---

**Default behavior**  
- `TestData` objects generate display names by default. When using a pure `IEnumerable<TTestData>` data source or `ArgsCode.Instance` in the conversion pipeline, `TestData.ToString()` (which includes `TestCaseName`) is used as the test-case display name.

---

**Public APIs for name creation**  
- **`INamedTestCase.GetDisplayName(string testMethodName)`** - instance API that returns the display name for a given `testMethodName`.  
- **`NamedTestCase.CreateDisplayName(...)`** - central helper that composes the final string (typically: `testMethodName` + `TestCaseName` + short result summary).  
- Both methods are deterministic, use only public data (`TestCaseName`, `GetResult()`), and do not mutate state.

---

**Conversion pipeline consistency**  
- The Core framework can reproduce the same display name when producing flattened `object?[]` rows or when adapters build framework objects directly. Adapters should call `INamedTestCase.GetDisplayName` (or `NamedTestCase.CreateDisplayName`) to ensure identical naming across paths.

---

**Supported framework hooks**  
- **MSTest** - `MemberDataAttribute.DynamicDisplayName`  
- **NUnit** - `TestCaseData.TestName`  
- **xUnit v3** - `TheoryDataRow.TestDisplayName`  

---

## Template Methods  

Template methods are small, deterministic extension points:
- the non-generic protected **`TestData.ToArgs(ArgsCode)`** materializes the argument shape;
- **`ITestData.ToParams(ArgsCode, PropsCode)`** is the public entry that validates strategy and applies property-selection;
- **`ITestData.GetResult()`** yields a stable textual result;
-  and adapters supply a **`Func<TTestData, TRow>`** to map instances into framework rows.  

---

### `object?[] TestData.ToArgs(ArgsCode)`
- **Role:** Base implementation that materializes the argument array according to `ArgsCode`.  
- **Implementation (base):**  

```csharp
public abstract class TestDataBase : NamedTestCase, ITestData
{
    protected virtual object?[] ToArgs(ArgsCode argsCode)
    => argsCode switch
    {
        ArgsCode.Instance => [this],
        ArgsCode.Properties => [TestCaseName],
        _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
    };

    protected static object?[] Extend<T>(
    Func<ArgsCode, object?[]> baseToArgs,
    ArgsCode argsCode,
    T? newArg)
    {
        var baseArgs = baseToArgs(argsCode);

        return argsCode switch
        {
            ArgsCode.Instance => baseArgs,
            ArgsCode.Properties => [.. baseArgs, newArg],
            _ => throw argsCode.GetInvalidEnumArgumentException(nameof(argsCode)),
        };
    }

    // Other members here
}
```

- **Extension behavior:** Uses `Extend(...)` helper in subclasses to append additional argument values in a deterministic order. Subclasses override `ToArgs` only to call `Extend(base.ToArgs, argsCode, newArg)` repeatedly; this keeps per-arity logic minimal and allocation-friendly.  

```csharp
// General 'TestData' depth
public class TestData<T1> : TestData
{
    public T1? Arg1 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg1);
}

public class TestData<T1, T2> : TestData<T1>
{
    public T2? Arg2 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg2);
}

// Continue up to T9.

// Abstract 'TestDataExpected<TResult>' base class
public abstract class TestDataExpected<TResult> : TestData, IExpected<TResult>
where TResult : notnull
{
    public TResult Expected { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Expected);

    // Other members here
}

// 'IReturns<TStruct>' specialization depth
public class TestDataReturns<TStruct, T1> : TestDataExpected<TStruct>, IReturns<TStruct>
where TStruct : struct
{
    public T1? Arg1 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg1);
}

public class TestDataReturns<TStruct, T1, T2> : TestDataReturns<TStruct, T1>
where TStruct : struct
{
    public T2? Arg2 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg2);
}

// Continue up to T9.

// 'IThrows<TException>' specialization depth
public class TestDataThrows<TException, T1> : TestDataExpected<TException>, IThrows<TException>
where TExtension : Extension
{
    public T1? Arg1 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg1);
}

public class TestDataThrows<TException, T1, T2> : TestDataThrows<TException, T1>
where TExtension : Extension
{
    public T2? Arg2 { get; init; }

    protected override object?[] ToArgs(ArgsCode argsCode)
    => Extend(base.ToArgs, argsCode, Arg2);
}

// Continue up to T9.
```

---

### `object?[] ITestData.ToParams(ArgsCode, PropsCode)`
- **Role:** Public canonical entry used by converters and adapters to obtain a flattened parameter array.  
- **Implementation (per code):**  
  - Validates `propsCode` when `argsCode == ArgsCode.Properties` (`propsCode.Defined(nameof(propsCode))`).  
  - Delegates to `ToArgs(argsCode)` and then applies **property trimming rules** via `Trim(...)` helpers.  

```csharp
public abstract class TestDataBase : NamedTestCase, ITestData
{
    public virtual object?[] ToParams(ArgsCode argsCode, PropsCode propsCode)
    {
        if (argsCode == ArgsCode.Properties)
        {
            _ = propsCode.Defined(nameof(propsCode));
        }

        return ToArgs(argsCode);
    }

    // Convenience overload for the most common use case:
    // use the 'PropsCode.Expected' property selection.
    public object?[] ToParams(ArgsCode argsCode)
    => ToParams(argsCode, PropsCode.Expected);

    protected static object?[] Trim(
        Func<ArgsCode, PropsCode, object?[]> baseToParams,
        ArgsCode argsCode,
        PropsCode propsCode,
        bool propsCodeMatches)
    {
        var baseParams = baseToParams(argsCode, propsCode);
        var strategyMatches =
            argsCode == ArgsCode.Properties &&
            propsCodeMatches;

        return strategyMatches ?
            baseParams[1..]
            : baseParams;
    }

    // Other members here
}
```

- **Behavioral guarantees:** **Validates strategies early**, returns a stable `object?[]`, and enforces `PropsCode` semantics (include/exclude `TestCaseName` and `Expected`) in one place.

```csharp
// General 'TestData' extension
public class TestData : TestDataBase
{
    public override sealed object?[] ToParams(ArgsCode argsCode, PropsCode propsCode)
    => Trim(base.ToParams, argsCode, propsCode,
        // Exclude 'TestCaseName' unless explicitly requested
        propsCode != PropsCode.TestCaseName);

    // Other members here
}

// Abstract 'TestDataExpected<TResult>' base class
public abstract class TestDataExpected<TResult> : TestDataBase, IExpected<TResult>
where TResult : notnull
{
    public override object?[] ToParams(ArgsCode argsCode, PropsCode propsCode)
    => Trim(base.ToParams, argsCode, propsCode,
        // Exclude 'TestCaseName' unless explicitly requested
        propsCode != PropsCode.TestCaseName);

    // Other members here
}

// 'IReturns<TStruct>' specialized extension
public abstract class TestDataReturns<TStruct> : TestDataExpected<TStruct>, IReturns<TStruct>
where TStruct : struct
{
    // 'TestCaseName' already excluded unless PropsCode.TestCaseName is selected
    public override sealed object?[] ToParams(ArgsCode argsCode, PropsCode propsCode)
    => Trim(base.ToParams, argsCode, propsCode,
        // Additionally exclude 'Expected' when generating return-value rows
        propsCode == PropsCode.Returns);

    // Other members here
}

// 'IThrows<TException>' specialized extension
public abstract class TestDataThrows<TException> : TestDataExpected<TException>, IThrows<TException>
where TException : Exception
{
    // 'TestCaseName' already excluded unless PropsCode.TestCaseName is selected
    public override sealed object?[] ToParams(ArgsCode argsCode, PropsCode propsCode)
    => Trim(base.ToParams, argsCode, propsCode,
        // Additionally exclude 'Expected' when generating exception rows
        propsCode == PropsCode.Throws);

    // Other members here
}
```

---

#### **Implementation patterns and guidance**
- **Single responsibility:** `ToArgs` handles *shape*; `ToParams` applies *property selection* and result trimming.  
- **Helpers:** `Extend(...)` appends new args per arity; `Trim(...)` removes `TestCaseName`/`Expected` when `PropsCode` indicates.  
- **Determinism & immutability:** All methods return new arrays and never mutate instances; ordering is stable for deduplication and hashing.  
- **Specialization:** `TestDataExpected<TResult>` overrides `ToArgs` to append `Expected` and centralizes result formatting; `TestDataReturns`/`TestDataThrows` set `ResultPrefix` and rely on the same helpers.

---

### `string ITestData.GetResult()`

#### **Role**  
  Provides a single, human-readable textual representation of the expected outcome. This value is used for test discovery, display in test runners, and for constructing the final `TestCaseName`.

#### **Implementation Overview**  
- Declared `abstract` on `TestDataBase`; each concrete branch supplies its own formatting strategy.  
- `TestData` implements the simplest form by returning the raw `_result` or a substituted fallback label.  
- `TestDataExpected<TResult>` introduces a **result-prefix template method** (`GetResultPrefix`) and a helper (`GetExpectedResult`) that combine a semantic prefix with a substituted expected value.  
- Specialized types (`Returns` and `Throws`) override the prefix template method to supply domain-specific prefixes and convert the typed `Expected` value into the final formatted result.

---

#### **Base Definition**

```csharp
public abstract class TestDataBase(string definition)
: NamedTestCase, ITestData
{
    private readonly string _definition = definition;
    private const string DefinitionString = "definition";

    public string GetDefinition()
    => GetOrSubstitute(_definition, DefinitionString);

    public abstract string GetResult();

    protected static string GetOrSubstitute(string? value, string substitute)
    => string.IsNullOrEmpty(value) ? substitute : value;

    // Other members here
}
```

---

#### **Extension Behavior**

1. **`TestData` - minimal result logic**  
  Returns either the raw `_result` or a fallback label (`"result"`).  

```csharp
public abstract class TestData(string definition, string result)
: TestDataBase(definition)
{
    private readonly string _result = result;
    private const string ResultString = "result";

    public override sealed string GetResult()
    => GetOrSubstitute(_result, ResultString);

    // Other members here
}
```

---

2. **`TestDataExpected<TResult>` - prefix pipeline + expected formatting**  
  This layer introduces the **template method** `GetResultPrefix()` and the helper `GetExpectedResult()`.  

Together, they produce structured output such as:  

```
returns 42
throws RuntimeTypeException
```

```csharp
public abstract class TestDataExpected<TResult>(string definition, TResult expected)
: TestDataBase(definition), IExpected<TResult>
where TResult : notnull
{
    private const string ExpectedString = "expected";
    private const string ResultsString = "results";

    public TResult Expected { get; init; } = expected;

    // Template method: implemented by derived types to supply semantic prefix
    public abstract string GetResultPrefix();

    protected string GetExpectedResult(string? expectedString)
    {
        var resultPrefix = GetResultPrefix();
        var expected = GetOrSubstitute(expectedString, ExpectedString);

        return $"{resultPrefix} {expected}";
    }

    protected string GetResultPrefix(string resultPrefix)
    => GetOrSubstitute(resultPrefix, ResultsString);

    // Other members here
}
```

---

3. **Specialized Types - finalize prefix + typed formatting**
  `TestDataReturns<TStruct>` and `TestDataThrows<TException>` override the prefix template method and convert the typed `Expected` value into the final result string.

```csharp
// 'TestDataReturns<TStruct>' specialization
public abstract class TestDataReturns<TStruct>(string definition, TStruct expected)
: TestDataExpected<TStruct>(definition, expected), IReturns<TStruct>
where TStruct : struct
{
    private const string ReturnsString = "returns";

    public override sealed string GetResultPrefix()
    => GetResultPrefix(ReturnsString);

    public override sealed string GetResult()
    => GetExpectedResult(Expected.ToString());

    // Other members here
}

// 'TestDataThrows<TException>' specialization
public abstract class TestDataThrows<TException>(string definition, TException expected)
: TestDataExpected<TException>(definition, expected), IThrows<TException>
where TException : Exception
{
    private const string ThrowsString = "throws";

    public override sealed string GetResultPrefix()
    => GetResultPrefix(ThrowsString);

    public override sealed string GetResult()
    => GetExpectedResult(Expected.GetType().Name);

    // Other members here
}
```

---

### `Func<TTestData, TRow>`

- **Role:**  
`CollectionConverter.ConvertDistinct<TTestData, TRow>(this IEnumerable<TTestData>, Func<TTestData, TRow>)` transforms a distinct sequence of `ITestData` into framework-ready rows. It supports both:
  - the **core**, framework-agnostic `object[]` conversion path, and  
  - **adapter-supplied**, framework-specific row types (e.g., `TestCaseData`, `TheoryDataRow`).  

The conversion itself is delegated to a `Func<TTestData, TRow>` - an abstract template method supplied by the adapter.  

---

#### **Entry semantics**
- **Signature context:**  
  Extension on `IEnumerable<TTestData>` used internally by `CollectionConverter.Convert` and `ConvertDistinct`.  
- **Validation:**  
  `ArgsCode` is validated once at the public entry point (fail fast).  
  `ConvertDistinct` only validates the collection and converter delegate.  
- **Deduplication:**  
  `ConvertDistinct` removes duplicates using `INamedTestCase` identity/equality semantics, ensuring converters receive **unique, stable** `TTestData` instances.  

---

```csharp
public static class CollectionConverter
{
    private static IEnumerable<TRow> ConvertDistinct<TTestData, TRow>(
        this IEnumerable<TTestData> testDataCollection,
        Func<TTestData, TRow> testDataConverter)
    where TTestData : notnull, ITestData
    {
        ArgumentNullException.ThrowIfNull(
            testDataCollection,
            nameof(testDataCollection));
        ArgumentNullException.ThrowIfNull(
            testDataConverter,
            nameof(testDataConverter));

        // Deduplicates based on 'INamedTestCase' identity/equality semantics
        HashSet<INamedTestCase> namedTestCases = new(NamedTestCase.Comparer);

        foreach (var testData in testDataCollection)
        {
            if (namedTestCases.Add(testData))
            {
                yield return testDataConverter(testData);
            }
        }
    }

    // Other members here
}
```

---

#### **Built-in object-array conversion (core)**
- **API used:** `testData.ToParams(argsCode, propsCode)` - public, canonical extractor that returns a stable `object?[]`.  
- **Purpose:** Produce framework-agnostic parameter arrays for simple adapters (`object[]` consumers).  
- **Contract:** The delegate must call the public `ToParams(...)` extractor when it needs flattened parameters.
- **Behavior:** Core handles this path directly; callers need only supply `ArgsCode` and `PropsCode` to control shape and property selection.

```csharp
public static class CollectionConverter
{
    public static IEnumerable<object?[]> Convert<TTestData>(
        this IEnumerable<TTestData> testDataCollection,
        ArgsCode argsCode,
        PropsCode propsCode)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testData.ToParams(argsCode, propsCode));

    public static IEnumerable<object?[]> Convert<TTestData>(
        this IEnumerable<TTestData> testDataCollection,
        ArgsCode argsCode)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testData.ToParams(argsCode));

    // Other members here
}
```

---

#### **Framework-specific row conversion (`TRow`)**
- **Role** - Adapter-supplied delegate that constructs a framework-specific row object (`TRow`) such as `TestCaseData` or `TheoryDataRow` from a concrete `TTestData`.
- **Signature** - `Func<TTestData, ArgsCode, string?, TRow>`  
  - **`TTestData`** - concrete `ITestData` instance.  
  - **`ArgsCode`** - resolved strategy, validated by `Convert` before invocation.  
  - **`string?`** - optional `testMethodName` used only for display or metadata.
- **Contract**  
  - Construct `TRow` directly from the public surface of `TTestData` using adapter-specific APIs.  
  - Use `testMethodName` only to populate display names in types that support dynamic display names.  
  - Return a **deterministic**, side-effect-free `TRow` for identical inputs.
- **Integration**
  - `ConvertDistinct` validates `ArgsCode` and performs identity deduplication before invoking the delegate.  
  - The core built-in object-array path (for simple consumers) remains available and uses `ToParams(...)`; the `TRow` delegate path is for adapters that need to build framework objects by calling the public `ToParams(...)` extractor


```csharp
public static class CollectionConverter
{
    public static IEnumerable<TRow> Convert<TTestData, TRow>(
        this IEnumerable<TTestData> testDataCollection,
        Func<TTestData, ArgsCode, string?, TRow> testDataConverter,
        ArgsCode argsCode,
        string? testMethodName)
    where TTestData : notnull, ITestData
    => testDataCollection.ConvertDistinct(
        testData => testDataConverter(
            testData,
            argsCode.Defined(nameof(argsCode)),
            testMethodName));

    // Other members here
}
```

---

#### Implementation notes
- Keep converters side-effect free and deterministic.  
- Preserve ordering and immutability so deduplication and hashing remain stable.

---

## Test Data Row Strategies

DynamicTestData provides five concrete strategies for emitting test data rows into test frameworks. These strategies span a spectrum from maximum type-safety and performance to maximum framework integration and metadata richness. All strategies operate on the same underlying `TTestData` model, allowing you to switch between them without rewriting your test data.

The five strategies fall into three conceptual categories:

1. **Typed row strategies**  
   - Typed `TTestData`  
   - `object[] { TTestData }`

2. **Flattened row strategy**  
   - Flattened `object?[]`

3. **Framework-specific row strategies**  
   - NUnit `TestCaseData`  
   - xUnit `TheoryDataRow`

---

### Typed `TTestData` Passed Directly

**Overview**  
The test method receives the test case object itself.  
No flattening, no wrapping, no array allocations.

**Strengths**  
- Fastest and most type-safe  
- Clean test methods (one parameter, many values)  
- Excellent debugging  
- Automatic display names  
- Zero overhead beyond object creation

**Weaknesses**  
- Only supported by frameworks that accept typed rows (xUnit v3, NUnit, MSTest MemberData)  
- Test method must accept a single parameter

---

### Flattened `object?[]`

**Overview**  
Each property becomes an element in an `object[]`.  
The test method receives multiple parameters.

**Strengths**  
- Universal compatibility  
- Required for multi-parameter test methods  
- Works in every major test framework

**Weaknesses**  
- Highest allocation and boxing overhead  
- Loses type identity  
- Display name must be injected  
- Harder to debug

---

### `object[] { TTestData }`

**Overview**  
A hybrid strategy: the row is an array, but the array contains only the `TTestData` instance.

**Strengths**  
- Good compromise between type-safety and compatibility  
- Only allocates a tiny 1-element array  
- Debugging remains strong  
- Often automatic display names

**Weaknesses**  
- Slight overhead compared to passing the object directly  
- Some frameworks require explicit display name injection

---

### Framework-Specific Data Types

DynamicTestData can emit rows using the native data-row types of specific test frameworks.  
These strategies provide richer metadata and tighter integration at the cost of portability.

Framework-specific types include:

- **NUnit `TestCaseData`**  
- **xUnit `TheoryDataRow`**

Both strategies wrap the converted row and attach metadata such as display names, expected values, and framework-specific attributes.

---

#### **NUnit `TestCaseData`**

A sample converter illustrating how to produce NUnit `TestCaseData` via 'CollectionConverter.Convert<TTestData, TestCaseData>':  

```csharp
// Converts a single 'ITestData' instance into an NUnit 'TestCaseData'.
public static TestCaseData TestDataToTestCaseData<TTestData>(
    TTestData testData,
    ArgsCode argsCode,
    string? testMethodName)
where TTestData : notnull, ITestData
{
    // Calls 'ToParams' to create an object array which contains
    // either a typed 'ITestData'-instance or its propertties.
    var row = testData.ToParams(argsCode, PropsCode.Returns);
    var returns = testData as IReturns;
    var isReturns = returns is not null;

    // The produced 'TestCaseData' contains the argument row
    // and a description (from 'TestCaseName').
    var testCaseData = new TestCaseData(row)
        .SetDescription(testData.TestCaseName)

    // For ArgsCode.Properties', assign 'TypeArgs' 
    // to the input type parameters.
    if (argsCode == ArgsCode.Properties)
    {
        var testDataType = typeof(TTestData);
        var typeArgs = testDataType.GetGenericArguments();

        // Remove 'TStruct' if 'IReturns' is implemented.
        testCaseData.TypeArgs = isReturns ?
            typeArgs[1..]
            : typeArgs;
    }

    // Creates an optional display name derived from 'testMethodName'.
    if (!string.IsNullOrEmpty(testMethodName))
    {
        var displayName = testData.GetDisplayName(testMethodName);
        testCaseData = testCaseData.SetName(displayName);
    }

    // If `testData` implements `IReturns`, attach its expected return value
    // so NUnit can consume it via the Returns mechanism of test functions.
    return isReturns ?
        testCaseData.Returns(returns.GetExpected())
        : testCaseData;
}

// CollectionConverter sample
public static IEnumerable<TestCaseData> ConvertToTestCaseDataCollection<TTestData>(
    IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,
    string? testMethodName = null)
where TTestData : notnull, ITestData
=> testDataCollection.Convert(
    TestDataToTestCaseData,
    argsCode,
    testMethodName);
```

---

**Strengths**  
- Richest metadata (description, categories, properties)  
- Full support for NUnit's `Returns` mechanism  
- Excellent debugging  
- Highly expressive test case definitions

**Weaknesses**  
- NUnit-only  
- More allocations and CPU work  
- More complex adapter logic

---

#### **xUnit `TheoryDataRow`**

A sample converter illustrating how to produce xUnit `TheoryDataRow` via 'CollectionConverter.Convert<TTestData, TheoryDataRow>':  

```csharp
public static TheoryDataRow TestDataToTheoryDataRow<TTestData>(
    TTestData testData,
    ArgsCode argsCode,
    string? testMethodName)
where TTestData : notnull, ITestData
{
    // Use flattened params in Properties mode, 
    // otherwise pass the typed TestData.
    object row = argsCode == ArgsCode.Properties ?
        testData.ToParams(argsCode)
        : testData;
    
    // Create the xUnit theory row with a unified display name.
    return new TheoryDataRow(row)
    {
        TestDisplayName =
            testData.GetDisplayName(testMethodName)
    };
}

// CollectionConverter sample
public static IEnumerable<TheoryDataRow> ConvertToTheoryDataRowCollection<TTestData>(
    IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,
    string? testMethodName = null)
where TTestData : notnull, ITestData
=> testDataCollection.Convert(
    TestDataToTheoryDataRow,
    argsCode,
    testMethodName);
```

---

**Strengths**  
- Clean integration with xUnit v3  
- Supports both typed and flattened rows  
- Deterministic display names  
- Low overhead

**Weaknesses**  
- xUnit-only  
- Less metadata than NUnit  
- Still allocates arrays when using flattened rows

---

### Choosing the Right Strategy

- **Typed `TTestData`**  
  Best performance, best type-safety, cleanest tests.

- **Flattened `object[]`**  
  Use when the test method requires multiple parameters.

- **`object[] { TTestData }`**  
  Best compromise for frameworks that require arrays but still benefit from typed objects.

- **Framework-Specific Data Types**  
  Use when you want rich metadata and deep integration with a specific test framework.
  - **NUnit** → richest metadata, categories, descriptions, `Returns`  
  - **xUnit** → deterministic naming, clean v3 integration, low overhead

---

![CsabaDu_DynamicTestData_RowGeneration_DecisionFlow](https://raw.githubusercontent.com/CsabaDu/CsabaDu.DynamicTestData/refs/heads/master/_Images/CsabaDu_DynamicTestData_RowGeneration_DecisionFlow.svg) 

---

**Comparison Table**

| Aspect | Typed `TTestData` | Flattened `object[]` | `object[] { TTestData }` | NUnit `TestCaseData` | xUnit `TheoryDataRow` |
|-------|-------------------|-----------------------|---------------------------|------------------------|------------------------|
| **Type safety** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Multi‑parameter support** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Framework compatibility** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ (NUnit only) | ⭐⭐ (xUnit only) |
| **Performance** | ⭐⭐⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| **Allocations** | Lowest | Highest | Low | Medium‑High | Low‑Medium |
| **Display name** | Automatic | Must inject | Usually automatic | Fully customizable | Fully customizable |
| **Metadata support** | Minimal | Minimal | Minimal | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Debugging** | Excellent | Weak | Good | Excellent | Good |
| **Supports Expected** | Via property | Via array | Via property | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Adapter complexity** | Lowest | Medium | Low | Highest | Low |

---

## Summary

**CsabaDu.DynamicTestData.Core** provides a compact, expressive, and type-safe foundation for modeling test cases, optimized for systematic, large-scale parameterized testing. Its layered DTO architecture cleanly separates identity, core contracts, specialization, and runtime intent, making every test case's shape and purpose explicit.

The package centers on **immutable DTOs**, well-scoped contracts, and a deterministic **Conversion Pipeline** that efficiently transforms DTOs into framework-specific representations with lazy enumeration and semantic deduplication. While designed with a practical arity limit of nine parameters and an initial learning curve, this investment yields substantial returns in long-term test suite maintainability, clarity, and robustness.

Self-documenting names and strategy enums deliver the traceability required for framework-agnostic test automation. In essence, the Core defines the identity and intent of test data; adapters and integration layers implement execution and reporting-enabling scalable, predictable testing with compile-time safety and human-readable diagnostics.

---

[← 🚀 Quick Start Guide](01-🚀-Quick-Start-Guide) | [↑ Top](#csabadudynamictestdatacore---architecture) | [🔍 Types →](03-🔍-Types)
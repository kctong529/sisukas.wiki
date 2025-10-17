Explore the complete documentation for *Sisukas* — from the core ideas behind its design to the technical details of its implementation.

Whether you’re here to understand the system conceptually or to start contributing to development, this wiki contains everything you need.

### 📚 What You’ll Find Here

* **[[Conceptual Overview](https://github.com/kctong529/sisukas/wiki/How-We-Filter,-A-Conceptual-Model)]** — Learn the theoretical foundations, guiding principles, and rationale behind Sisukas.
* **[[Developer Guide](https://github.com/kctong529/sisukas/wiki/Sisukas-Developer-Guide)]** — Get a hands-on view of the architecture, setup process, and development workflow.
* **[[Glossary](https://github.com/kctong529/sisukas/wiki/Sisukas-System-Glossary-(v1.0))]** — Look up key terms and system vocabulary to stay on the same page.

---

> 💡 *Tip:* Start with the **Conceptual Overview** to understand the big picture before diving into implementation details.

---

## Don't Miss Out

The **sisukas-core** project is a **production-quality npm package side project** derived from the proven filtering system behind the Sisukas web app. That system already handles real academic data and complex, human-like filtering logic such as:

> “I want courses starting next period that are either part of my program or taught by my favorite professor.”

This natural reasoning blends **firm requirements** (must start next period, must be open for registration) with **flexible alternatives** (program courses *or* minor courses *or* anything taught by Professor Milo).
The web version of Sisukas turns this kind of natural logic into clean, evaluable, and efficient filtering. Now, with **sisukas-core**, we’re distilling that capability into a **standalone, framework-neutral npm package** that any developer can use.


### 🎯 The Vision

The long-term goal of **sisukas-core** is to make **schema-driven filtering** intuitive and powerful for any data model — not just academic courses. Whether your data lives in **MySQL, PostgreSQL, MongoDB**, or an in-memory dataset, sisukas-core lets you describe your schema once and instantly gain a **complete, customizable filtering system**.

It works seamlessly with **major frontend frameworks** (React, Svelte, Vue, Angular) and **backend setups**. In just a couple of minutes, developers can expose a structured set of filters that **non-technical users** can understand and use — without ever writing a query themselves.

This makes sisukas-core ideal for:

* Dashboards and analytics interfaces
* Content or data management tools
* Internal admin panels and research systems
* Any app that needs expressive, user-friendly filtering


### 🧩 The Current Focus: Generalized Date Filtering

To build this properly, we’re starting with one of the most universal and challenging domains — **dates**.

The first milestone of sisukas-core delivers a **generalized date filtering engine** that:

* Normalizes **single dates**, **ranges**, and **semantic periods** (like *Week 42* or *Spring Semester*) into a unified internal model.
* Supports rich operators (`before`, `after`, `within`, `overlaps`, etc.) through clean, reusable abstractions.
* Provides **strict type safety**, **comprehensive test coverage**, and **framework-agnostic design** for consistent use in any environment.

This foundation will anchor all future field types — strings, numbers, enums, arrays, nested objects — and unify how filters are described, validated, and executed.


### ⚙️ Built for Production from Day One

**sisukas-core** follows serious engineering standards from the start:

* **TypeScript-first architecture** – all field types and operators are strongly typed and self-documenting.
* **Comprehensive test suite** – ensures correctness and stability across edge cases.
* **Zero dependencies** – lightweight, portable, and future-proof.
* **Serializable and deterministic** – filters can be saved, shared, and rehydrated exactly.
* **Performance-aware** – built-in short-circuit evaluation and complexity control for safe scalability.

The package is designed to be **dropped into production environments** with minimal setup — yet fully extensible for custom data types or operators.


### 👩‍💻 Why Join Now

For new contributors, **sisukas-core** offers a rare combination of clarity, maturity, and openness.
The conceptual foundation is already tested and proven in the Sisukas web app, but the **npm version is at an early enough stage** that contributors can directly influence its architecture, abstractions, and roadmap.

You’ll work on:

* Designing schema definitions and operator logic
* Implementing type-safe filter builders and evaluators
* Building test suites and documentation for production-grade usage
* Ensuring that developers — in any framework or database ecosystem — can enable advanced filtering with a **two-minute setup**

This is not a toy project. **sisukas-core** is a **serious open-source library** that aims to bridge human reasoning and machine logic — turning intuitive requirements into structured, maintainable, and performant filters across any data source.


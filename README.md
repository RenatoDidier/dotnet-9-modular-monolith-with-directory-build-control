# Modular Monolith Architecture with .NET 9.0

This project was built using **.NET 9.0** and follows a **Modular Monolith** structure aligned with **Clean Architecture** principles.  

---

## 📐 Architectural Style: Modular Monolith + Clean Architecture

The system is designed as a **Modular Monolith**, which organizes the application into well-defined, isolated modules.  
Each module represents a business capability and encapsulates its domain, application logic, and infrastructure concerns following Clean Architecture layering:

- **Domain Layer** – Enterprise-level rules, aggregates, value objects, domain events.
- **Application Layer** – Use cases, orchestrations, DTOs, ports, interfaces.
- **Infrastructure Layer** – External services, data access, persistence, messaging, files.
- **API Layer** – Input endpoints for external communication.

This structure increases clarity, testability, and separation of concerns across the entire system.

---

## 🚀 Why a Modular Monolith?

A Modular Monolith offers an excellent balance between **simplicity** and **scalability**:

### ✔ Benefits
- **Reduced operational complexity** compared to microservices (single deployment, no distributed tracing, simpler debugging).
- **Strict module boundaries**, preventing accidental coupling and ensuring clean separation of responsibilities.
- **Independent evolution** of each feature module.
- **Improved maintainability** thanks to isolated business contexts.
- **Lower infrastructure cost** compared to a distributed architecture.

### 🔄 Prepared for Future Microservices

When module boundaries are well-defined and responsibilities are respected within each layer, the system becomes **semi-prepared for future extraction into microservices**:

- Each module already acts like a service with its own domain and application logic.
- Communication patterns can be mapped 1:1 when extracted.
- Minimal refactoring is needed because modules do not leak domain responsibilities.
- The migration becomes evolutionary instead of rewriting the entire system.

This means the application benefits from the simplicity of a monolith today, while keeping the door open for strategic microservice extraction later.

---

## 🗂 Directory.Build for Centralized Configuration

The project makes extensive use of **Directory.Build.props** and **Directory.Packages.props** to centralize settings shared across all layers and modules.

### ✔ Benefits of Using Directory.Build

- **Consistent configuration across the entire solution**
  - No duplicated settings for nullable contexts, analyzers, versioning, warnings, or treat-warnings-as-errors.
- **Reduced maintenance effort**
  - Updates to compiler flags or package versions are done in one place.
- **Improved architectural governance**
  - Enforces a standard structure, coding practices, and cross-project rules.
- **Works perfectly with Modular Monoliths**
  - Ensures that all modules follow the same conventions without manual alignment.

In complex solutions with many libraries and modules, centralizing the configuration through Directory.Build files significantly increases productivity and prevents configuration drift.

---

## 📚 Project Goals

- Provide a clean and extensible foundation for building large-scale enterprise systems.
- Ensure clear separation of concerns through Clean Architecture.
- Enable the evolution to microservices **only if the business requires it**, not by premature architectural decisions.
- Standardize architectural and build configurations using Directory.Build.
# API Versioning Strategies

This repository contains Task 5 of my AI/ML Internship project, focused on evaluating API versioning strategies for evolving APIs.

## Objective

The objective of this task is to analyze different API versioning approaches and recommend the most suitable strategy for an orchestrator API.

As APIs evolve over time, versioning helps maintain backward compatibility and prevents breaking changes for existing clients.

---

## Topics Covered

This project includes:

* URI Versioning
* Header Versioning
* Query Parameter Versioning
* Backward Compatibility Strategies
* Final Recommendation

---

## Versioning Approaches Compared

### 1. URI Versioning

Example:

```http
/api/v1/resource
```

### 2. Header Versioning

Example:

```http
Accept: application/vnd.api.v1+json
```

### 3. Query Parameter Versioning

Example:

```http
/api/resource?version=v1
```

---

## Backward Compatibility Strategies

* Additive-only changes
* Deprecation headers
* Sunset policies

---

## Recommendation

After comparing all strategies, URI Versioning is recommended because it provides:

* Clear version visibility
* Easy debugging
* Better maintainability
* Simpler integration for AI/ML APIs

---

## Project Structure

```bash
api-versioning-strategies/
│
├── 05_versioning.md
└── README.md
```

---

## Deliverable

* `05_versioning.md` → Complete documentation for API versioning strategies

---

## Author

Kanika Soni
AI/ML Intern

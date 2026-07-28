# Project Overview

## Product Description
EduOS Beta is a web-based operating system for a language learning center. Its purpose is to bring essential educational and administrative functions into one coherent digital experience that is practical, accessible, and future-ready.

## Primary Users
The product is intended for several groups of users:
- center administrators who need visibility and control over operations
- teachers who require straightforward tools for teaching-related workflows
- learners who benefit from clear and accessible digital experiences
- support and operations staff who need consistent processes and reliable systems

## Architecture Vision
The architecture should be modular and maintainable. The application should be designed so that individual areas of the product can evolve independently without creating unnecessary coupling between features.

The initial architecture vision emphasizes:
- a clear separation of concerns between presentation, business logic, and data access
- a mobile-first interface that remains usable across devices
- strict typing and predictable code structure
- reusable UI patterns and shared application primitives
- a foundation that can later support additional features and integrations

## Scalability Goals
EduOS should be designed to scale in both technical and organizational ways:
- support growth in users, features, and content
- remain maintainable as the team expands
- allow new modules to be introduced without major rework
- support future integrations and external services
- preserve performance and stability as the system matures

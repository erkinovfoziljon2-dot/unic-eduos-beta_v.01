# Coding Standards

## Naming Conventions
Use descriptive, intention-revealing names. Favor clarity over brevity.

- variables and functions should use clear camelCase names
- constants should use uppercase naming where appropriate
- types and interfaces should use meaningful PascalCase names
- avoid ambiguous abbreviations unless they are widely understood

## File Naming
- use lowercase names where possible
- use descriptive file names that reflect purpose
- keep file names consistent across the project

## Component Naming
- use PascalCase for component names
- keep components focused on a single responsibility
- prefer composition over large monolithic components

## Hooks
- hooks should be named with the prefix use
- keep hooks focused on reusable behavior
- avoid mixing unrelated concerns inside a single hook

## Types and Interfaces
- define explicit types and interfaces for shared contracts
- prefer interfaces for object shapes that may evolve over time
- use unions and discriminated types when they improve clarity

## Functions
- keep functions small and focused
- avoid hidden side effects when possible
- prefer pure functions for business logic where appropriate

## Formatting
- keep formatting consistent across the codebase
- use readable indentation and spacing
- ensure files are easy to scan and review

## Imports
- keep imports organized and intentional
- avoid unused imports
- prefer local imports that match the module responsibility

## Folder Organization
- group related files together
- keep feature-specific code close to the feature it supports
- place shared infrastructure in clearly named shared areas

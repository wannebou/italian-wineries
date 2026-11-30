# Logical Data Model

## Purpose

This document describes the logical relational
data model of the Winery Addresses project.

## Entities

- Winery
- Address
- Winery Address

## Entity Relationship Diagram

```mermaid
erDiagram
    WINERY ||--o{ WINERY_ADDRESS : has
    ADDRESS ||--o{ WINERY_ADDRESS : associated_with


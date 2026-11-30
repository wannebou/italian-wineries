# Logical Data Model

## Purpose

This document describes the logical relational
data model of the Winery Addresses project.

## Entities

- winery
- address
- winery_address
- postal_code
- municipality
- province
- region
- country

## Entity Relationship Diagram

```mermaid
erDiagram
    winery ||--o{ winery_address : has
    address ||--o{ winery_address : associated_with
    postal_code ||--o{ address: has
    municipality ||--o{ address: is into
    province ||--o{ municipality: is into
    region ||--o{ province: is into
    country ||--o{ region: is into


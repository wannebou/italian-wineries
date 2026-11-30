# Physical Data Model

## Purpose

This document describes the phisical structure/model of the Italian Wineries project DB.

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
    winery {
        winery_id BIGINT PK
        winery_name VARCHAR(255)
        winery_website_url VARCHAR(255)
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    address ||--o{ winery_address : associated_with
    postal_code ||--o{ address: has
    municipality ||--o{ address: is_into
    province ||--o{ municipality: is_into
    region ||--o{ province: is_into
    country ||--o{ region: is_into


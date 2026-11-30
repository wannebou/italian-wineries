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
    winery_address {
        winery_address_id BIGINT PK
        winery_id BIGINT FK
        address_id BIGINT FK
        address_type VARCHAR(100)
        is_primary BOOLEAN
        valid_from TIMESTAMP
        valid_to TIMESTAMP
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    address {
        address_id BIGINT PK
        address_raw VARCHAR(1000)
        address_formatted VARCHAR(1000)
        street_name VARCHAR(1000)
        street_number VARCHAR(100)
        latitude NUMERIC(9,6)
        longitude NUMERIC(9,6)
        geocoding_provider VARCHAR(255)
        geocoding_accuracy VARCHAR(255)
        geocoding_place_id BIGINT
        geocoded_at TIMESTAMP
        municipality_id BIGINT FK
        postal_code_id BIGINT FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    postal_code ||--o{ address: has
    postal_code {
        postal_code_id BIGINT PK
        postal_code VARCHAR(100)
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    municipality ||--o{ address: is_into
    municipality {
        municipality_id BIGINT PK
        municipality_name VARCHAR(255)
        province_id BIGINT FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    province ||--o{ municipality: is_into
    province {
        province_id BIGINT PK
        province_name VARCHAR(255)
        region_id BIGINT FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    region ||--o{ province: is_into
    region {
        region_id BIGINT PK
        region_name VARCHAR(255)
        country_id BIGINT FK
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }
    country ||--o{ region: is_into
    country {
        country_id BIGINT PK
        country_name VARCHAR(255)
        country code VARCHAR(100)
        created_at TIMESTAMP
        updated_at TIMESTAMP
    }


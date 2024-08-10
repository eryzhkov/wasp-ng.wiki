# Technical Specification / Development plan

## Intro

The specifications below are for the #issue-43.

## Database changes

The following columns to be added to the core.users:

- is_locked bool not null default true
- failed_logins-counter int not null default 0
- last_failed_login_at timestampz

Add new table core.data_types:

- id uuid PK
- data_type_code varchar(20) not null
- description text not null
- created_at timestampz not null
- updated_at timestampz not null

Add new table core.wasp_core_config:

- id uuid PK
- key varchar(100) not null unique
- value text not null
- ref_data_types uuid not null FK
- created_at timestampz not null
- updated_at timestampz not null

## Authentication logic changes

### Configuration

We need a bean to hold the parameters from the web_core_config tables. The bean should keep the configuration parameters in the internal data structure for the quick access and provide a way to update them for the authorized users (CORE_MANAGER role???).
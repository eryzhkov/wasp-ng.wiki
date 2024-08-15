# Technical Specification / Development plan

## Intro

The specifications below are for the [issue-43](../../issue/43)

## Database changes

The following columns to be added to the core.users:

- is_locked bool not null default true
- failed_logins_counter int not null default 0
- last_failed_login_at timestampz

Add new table core.data_types (as a workaround - all configuration parameters names and data types are strictly defined and the application is aware about all of them; the application can read and validate the configuration during start up and we don't need any special tables for data types):

- id uuid PK
- data_type_code varchar(20) not null
- description text not null
- created_at timestampz not null
- updated_at timestampz not null

Add new table core.wasp_core_config:

- id uuid PK
- key varchar(100) not null unique
- value text not null
- description text not null,
- ref_data_types uuid not null FK
- created_at timestampz not null
- updated_at timestampz not null

The following configuration parameters have to be added:

```sql

-- ???
insert into core.data_types (id, data_type_code, description, created_at, updated_at)
values (uuid_generate_v4(), 'INTEGER', 'Describes a positive/negative integer value.', now(), now());

-- ???
insert into core.data_types (id, data_type_code, description, created_at, updated_at)
values (uuid_generate_v4(), 'MINUTE', 'Describes a minute (positive integer value).', now(), now());

insert into core.web_core_config (id, key, value, ref_data_types, created_at, updated_at) 
select uuid_generate_v4(), 'MAX_FAILED_LOGINS', '3', 'Maximal number of the failed logins', id, now(), now() 
from core.data_types where data_type_code = 'INTEGER';

insert into core.web_core_config (id, key, value, ref_data_types, created_at, updated_at) 
select uuid_generate_v4(), 'LOCK_EXPIRATION_TIME', '5', '???', id, now(), now() 
from core.data_types where data_type_code = 'MINUTE';

```

## Authentication logic changes

### Configuration

We need a bean to hold the parameters from the web_core_config tables. The bean should keep the configuration parameters in the internal data structure for the quick access and provide a way to update them for the authorized users (CORE_MANAGER role???).
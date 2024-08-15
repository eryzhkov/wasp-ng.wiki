# Lock Account Policy / Technical Specification / Development plan

## Intro

The specifications below are for the [issue-42](../issues/42)

## The Lock Account Policy (LAP) requirements

The LAP should define conditions for locking/unlocking user account when the number of the failed login attempts equal to the configured one.

### LAP data

The LAP operates with the following facts:

- The failed login time interval (FLTI). The interval defines a maximal period of time between login attempts to decide if the TNFLA (see below) should be increased or not.
- The total number of the failed login attempts (TFL). By default, the number is zero. The number of the failed login attempts should be increased by 1 for every failed login if the previous failed login was took place less than the FLTI. Otherwise, the TNFLA should be set to 1.
- The maximal number of the failed logins in a row (MFL). It defines the threshold for the TFLA. If TFL == MFL the user account is locked for the defined time (see below).
- The lock expiration time (LET). It defines a time period when the account is treated as locked and a user cannot authenticate.
- The timestamp of the last failed login.
- The timestamp of the lock account event.

### Authentication policy changes

Right after the authentication provider (AP) gets the user details but before the authentication process the AP does the steps:

1. AP checks if the account is locked.
2. If the account is locked AP checks when the account was locked:
3. If more time has passed than the LET the account shall be unlocked (the timestamp of the lock account event is set to null, the TFL is set to 0, save changes to the data storage) and AP shall proceed with normal authentication way.
4. If less time has passed that the LET the BadCredentialException is thrown.

If a user is not locked but cannot be authenticated because of bad credentials:

1. Get the timestamp of the last failed login
2. If (the timestamp + FLTI) <= (the current time) then set TFL to 0
3. Increase the TFL by 1
4. Set the last login timestamp to the current time
5. Compare the TFL and MFL: 
6. If TFL == MFL then set the lock timestamp to the current time, save changes and throw BadCredentialException
7. If TFL < MFL then save changes and throw BadCredentialException

If a user was authenticated:

1. Set the last failed login to null
2. Set the TFL to 0
3. Set the lock account timestamp to null
4. Save changes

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
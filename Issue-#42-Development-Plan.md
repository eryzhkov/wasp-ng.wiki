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
- the account status LOCKED

### The updated authentication logic

Right after the authentication provider (AP) gets the user details but before the authentication process the AP does the steps:

1. AP checks if the account is locked (is status LOCKED?)
2. If the account is locked AP checks when the account was locked:
3. If more time has passed than the LET the account shall be unlocked (the timestamp of the lock account event is set to null, the TFL is set to 0, save changes to the data storage) and AP shall proceed with normal authentication way.
4. If less time has passed that the LET the BadCredentialException (?) is thrown.

If a user is not locked but cannot be authenticated because of bad credentials:

1. Get the timestamp of the last failed login
2. If (the timestamp + FLTI) <= (the current time) then set TFL to 0 (the previous failed login was quite long ago)
3. Increase the TFL by 1
4. Set the last failed login timestamp to the current time
5. Compare the TFL and MFL: 
6. If TFL == MFL then set the lock timestamp to the current time, set account status to LOCKED, save changes and throw BadCredentialException (?)
7. If TFL < MFL then save changes and throw BadCredentialException (?)

If a user was authenticated:

1. Set the last failed login to null
2. Set the TFL to 0
3. Set the lock account timestamp to null
4. Save changes

## Database changes

The following columns to be added to the core.users:

- locked_at timestampz
- failed_logins_counter int not null default 0
- last_failed_login_at timestampz

Add new table core.wasp_core_config:

- id uuid PK
- key varchar(100) not null unique
- value text not null
- description text not null,
- created_at timestampz not null
- updated_at timestampz not null

The following configuration parameters have to be added:

```sql

insert into core.web_core_config (id, key, value, description, created_at, updated_at) 
values (uuid_generate_v4(), 'MAX_FAILED_LOGINS', '3', 'Maximal number of the failed logins', now(), now());

insert into core.web_core_config (id, key, value, description, created_at, updated_at) 
values (uuid_generate_v4(), 'FAILED_LOGINS_INTERVAL_MINUTES', '3', 'The maximal time period between failed logins', now(), now());

insert into core.web_core_config (id, key, value, description, created_at, updated_at) 
values (uuid_generate_v4(), 'LOCK_EXPIRATIOM_TIME_MINUTES', '10', 'It defines how many time (in minutes) shall be passed to unlock the locked account', now(), now());

```

## Open questions

### 1. What about the embedded user?

Right now the embedded user is not stored in the database and has maximal permissions in the application. It looks like there is no way to lock the user. It's a potential security breach...

Workaround 1. All LAP related information for the user can be kept just in-memory.

**Workaround 2**. There is no more any embedded users. The application checks during start up if the user with the defined name is present in the database. If not, the application just creates one. So, there is no need for the special branch in the authentication logic for the embedded user.
# Database changes

The following columns to be added to the core.users:

- is_locked bool not null default true
- failed_logins-counter int not null default 0
- last_failed_login_at timestampz

# Authentication logic changes
Welcome to the eFiling wiki!

Test1:  List of All Passwords
Level: MEDIUM
Category: Data Discovery

rolname                            rolpassword
pg_monitor
pg_read_all_settings
pg_read_all_stats
pg_stat_scan_tables
pg_signal_backend
postgres                           md51043664c59c1f4bdd471dfcd4c0c3519
vascan                             md556a60ebd0fd8af0a825fa12f265d0062

Test2: SSL is not enabled
Level: LOW
Category: Configuration
Description:
SSL is not enabled. Please set this value to ON.

We require SSl Certificate


Test3: Public schema exists
Level: LOW
Category: Configuration
Description:
This check indicates that public schema exists.
By default PostgresSQL use a public schema used for store information about the databases, tables, procedures.
This schema by default is accessible by all users, so all users can see every tables structure or procedures.
It's recommended to remove the public schema and create a new protected schema.
To remove and create schemas you should use Schemas operations as described in POSTGRESQL documentation.



Test4: Non-Default Unix socket permissions are configured
Level: LOW
Category: Configuration
Description:
Non-Default Unix socket permissions are configured. I have set this value to 511.



Test5: Default port used enabled
Level: LOW
Category: Configuration
Description:
Default port used enabled. This port is well known and i have changed this port to 5454.

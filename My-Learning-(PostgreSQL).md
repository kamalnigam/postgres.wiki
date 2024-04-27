## Problem: Password authentication failed at CMD (Windows).

## Solution:- 
* Change the METHOD of all rows in your pg_hba.conf file from scram-sha-256 to trust
* Add the bin folder of the Postgres installation to the path, if you haven't
* Open the command prompt and enter psql -U postgres. You won't be asked for a password here.
* Enter \password postgres
* Choose and confirm your password
* Revert pg_hba.conf to the original state
### These are some important commands when I was learning isolation level in Postgres.
* SHOW server_version; 
* SHOW transaction_isolation;
* SHOW default_transaction_isolation;
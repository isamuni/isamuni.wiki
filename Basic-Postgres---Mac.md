# Installation

If you use homebrew, simply run `brew install postgresql`

# Usage

`psql -U <username> -d <db_name>`

**Show all tables**

`\dt` (this works on the psql CLI only) or `SELECT * FROM pg_catalog.pg_tables` 


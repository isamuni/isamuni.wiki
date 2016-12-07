Homebrew installs a new version of postgres, but your postgres data folder is not upgraded. This will make your app fail with the error:

```
[2016-12-07 11:43:20] ERROR PG::ConnectionBad: could not connect to server: Connection refused
	Is the server running on host "localhost" (::1) and accepting
	TCP/IP connections on port 5432?
could not connect to server: Connection refused
	Is the server running on host "localhost" (127.0.0.1) and accepting
	TCP/IP connections on port 5432?
```

If you run `psql` from the command line you might get this error:
```
psql: could not connect to server: No such file or directory
	Is the server running locally and accepting
	connections on Unix domain socket "/tmp/.s.PGSQL.5432"?
```

And the server log, `/usr/local/var/postgres/server.log`, will give you additional information about the error.

This is a solution that worked for me (sic2):

```
# WARNING: the process below will destroy any existing postgres databases you may have

# run install
brew install postgresql --force

# stop the running postgres server (if any)
pg_ctl -D /usr/local/var/postgres stop

# destroy your postgres data directory  (you will have to supply root password to do this)              
sudo rm -rf /usr/local/var/postgres

# make yourself owner of the postgres folder
sudo chown -R username:group /usr/local/var/postgres

# recreate a postgres data dir
initdb /usr/local/var/postgres -E utf8

# start postgres server manually (may not be needed)
postgres -D /usr/local/var/postgres
```

### Sources
https://github.com/Homebrew/legacy-homebrew/issues/35240

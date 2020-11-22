<a name="user_guide" />

## User guide

SQL Runner is a zero-dependency binary and can be found at the following locations:

- Linux: http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_linux_amd64.zip ([SHA1 Checksum](http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_linux_amd64.zip.sha1))
- Windows: http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_windows_amd64.zip ([SHA1 Checksum](http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_windows_amd64.zip.sha1))
- macOS: http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_darwin_amd64.zip ([SHA1 Checksum](http://dl.bintray.com/snowplow/snowplow-generic/sql_runner_0.9.1_darwin_amd64.zip.sha1))

Once downloaded, unzip it (Linux for example):

`$ unzip sql_runner_0.9.1_linux_amd64.zip`

Run it like so:

```
./sql-runner --help
sql-runner version: 0.9.1
Run playbooks of SQL scripts in series and parallel on Redshift and Postgres
Usage:
  -checkLock string
    	Checks whether the lockfile already exists
  -consul string
    	The address of a consul server with playbooks and SQL files stored in KV pairs
  -consulOnlyForLock
    	Will read playbooks locally, but use Consul for locking.
  -deleteLock string
    	Will attempt to delete a lockfile if it exists
  -dryRun
    	Runs through a playbook without executing any of the SQL
  -fillTemplates
    	Will print all queries after templates are filled
  -fromStep string
    	Starts from a given step defined in your playbook
  -help
    	Shows this message
  -lock string
    	Optional argument which checks and sets a lockfile to ensure this run is a singleton. Deletes lock on run completing successfully
  -playbook string
    	Playbook of SQL scripts to execute
  -runQuery string
    	Will run a single query in the playbook
  -showQueryOutput
    	Will print all output from queries
  -softLock string
    	Optional argument, like '-lock' but the lockfile will be deleted even if the run fails
  -sqlroot string
    	Absolute path to SQL scripts. Use PLAYBOOK, BINARY and PLAYBOOK_CHILD for those respective paths (default "PLAYBOOK")
  -var value
    	Variables to be passed to the playbook, in the key=value format
  -version
    	Shows the program version
```
### Building

Assuming git, **[Vagrant][vagrant-install]** and **[VirtualBox][virtualbox-install]** installed:

```bash
 host> git clone https://github.com/snowplow/sql-runner
 host> cd sql-runner
 host> vagrant up && vagrant ssh
guest> cd /opt/gopath/src/github.com/snowplow/sql-runner
guest> sudo su
guest> source ~/.profile
guest> dep ensure
guest> exit
guest> go build -o sql-runner ./sql_runner/
```

### Testing

Assuming [Building](#building) complete:

1. Set the root dir of the project as an environment variable.  If you are building out of Vagrant:
  - `export TRAVIS_BUILD_DIR=/vagrant`
2. Run the setup script for local development:
  - `./integration/setup_local.sh`
3. Ensure requisite packages are installed.
  - `dep ensure`
4. Run the project test suite:
  - `go test ./sql_runner/`
5. Build SQL Runner:
  - `go build -o sql-runner ./sql_runner/`
6. Run the integration test suite:
  - `./integration/run_tests.sh`

### Publishing

This is handled through CI/CD on Travis.

[vagrant-install]: http://docs.vagrantup.com/v2/installation/index.html
[virtualbox-install]: https://www.virtualbox.org/wiki/Downloads

[travis]: https://travis-ci.org/snowplow/sql-runner
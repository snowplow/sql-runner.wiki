### Building

Assuming git, **[Vagrant] [vagrant-install]** and **[VirtualBox] [virtualbox-install]** installed:

```bash
 host> git clone https://github.com/snowplow/sql-runner
 host> cd sql-runner
 host> vagrant up && vagrant ssh
guest> cd /opt/gopath/src/github.com/snowplow/sql-runner
guest> godep go build -o sql-runner ./sql_runner/
```

### Testing

Assuming [Building](#building) complete:

1. Set the root dir of the project as an environment variable.  If you are building out of Vagrant:
  - `export TRAVIS_BUILD_DIR=/vagrant`
2. Run the setup script for local development:
  - `./integration/setup_local.sh`
3. Run the project test suite:
  - `godep go test ./sql_runner/`
4. Build SQL Runner:
  - `godep go build -o sql-runner ./sql_runner/`
5. Run the integration test suite:
  - `./integration/run_tests.sh`

### Publishing

Assuming **[Travis] [travis]** is green and versions updated:

```bash
 host> vagrant push
```

This will build an individual artifact for Windows, OSX and Linux all in 64 bit.  All artifacts are stored in the `dist/` directory.

[vagrant-install]: http://docs.vagrantup.com/v2/installation/index.html
[virtualbox-install]: https://www.virtualbox.org/wiki/Downloads

[travis]: https://travis-ci.org/snowplow/sql-runner
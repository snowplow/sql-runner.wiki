### Building

Assuming [go][go-url], [docker][docker-url] and [docker-compose][docker-compose-url] are installed:

```bash
 host> git clone https://github.com/snowplow/sql-runner
 host> cd sql-runner
 host> make setup-up    # Launches Consul + Postgres for testing
 host> make             # Builds sql-runner binaries
 host> make test        # Runs unit tests

 # DISTRO specifies which binary you want to run integration tests with
 host> DISTRO=darwin make integration
```

_Note_: You will need to ensure that `~/go/bin` is on your PATH for `gox` to work - the underlying tool that we use for building the binaries.

When you are done with testing simply execute `make setup-down` to terminate the docker-compose stack.

To reset the testing resources execute `make setup-reset` which will rebuild the docker containers.  This can be useful if the state of these systems gets out of sync with what the tests expect.

To remove all build files:

```bash
guest> make clean
```

To format the golang code in the source directory:

```bash
guest> make format
```

**Note:** Always run `make format` before submitting any code.

**Note:** The `make test` command also generates a code coverage file which can be found at `build/coverage/coverage.html`.

### Publishing

This is handled through CI/CD on Travis.

[go-url]: https://golang.org/doc/install
[docker-url]: https://docs.docker.com/get-docker/
[docker-compose-url]: https://docs.docker.com/compose/install/

[travis]: https://travis-ci.org/snowplow/sql-runner
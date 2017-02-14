Contributing code typically requires setting up the project locally.

Begin by cloning the repository:

```sh
git clone git@github.com:jmeas/api-pls.git
```

`cd` into the directory, and run `npm install` to download the dependencies.

### Developer scripts

- `npm run lint` - Lint the source files
- `npm run coverage` - Generate a code coverage report
- `npm test`- Lint, then run the unit tests

### Running the tests

Running the tests requires setting up a local Postgres database. For instructions on how to do that, refer to the api-pls [Example Project](https://github.com/jmeas/api-pls-example#how-can-i-start-a-postgresql-database-to-run-this-example).

### Enabling logs in tests

The api-pls server logs are disabled in tests. To turn them back on, set the `TEST_LOGS` environment variable to `true`. For instance,

`TEST_LOGS=true npm test`


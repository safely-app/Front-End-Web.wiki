# Font-End-Web wiki

Welcome to Safely's Front-End-Web wiki!

## Notes

- This project uses `yarn` but it should work as well with `npm`.

## How to run

- To start the development server use `yarn start`.

## How to test

- To launch all tests related to modification since last commit use `yarn test`.
- To launch a specific test file use `yarn test <the_test_file_path>`.
- To launch all tests use `yarn test --watchAll`.
- To generate code coverage use `yarn test --watchAll --coverage`. It will generate code coverage artifacts in the `coverage` folder.

## How to use mock APIs

- Mock APIs are defined in the `mock/src/db.json` file.
- To launch the mock API server use `run-mock-api.sh` script.
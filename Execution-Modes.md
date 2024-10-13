There are two main modes to run `vulncov`:
1. **Scenario 1**: Run Coverage and Semgrep for me.
2. **Scenario 2**: Use already existing Semgrep and Coverage outputs.

Each scenario requires different inputs, as shown in the help section.

## Scenario 1: Run Coverage and Semgrep for me

`vulncov` needs Semgrep and coverage JSON files as input, but if you want `vulncov` to handle everything, just specify the following parameters:

```
  -p PYTEST_FOLDER, --pytest_folder PYTEST_FOLDER
                        Path to the folder containing pytest tests.
  -t TARGET_APP, --target_app TARGET_APP
                        Path to the target application source code.
  -req REQ_FILE, --req_file REQ_FILE
                        Path to the requirements file for the target app.
```

Example command:
```shell
vulncov -p demo/tests -t demo/ -req demo/requirements.txt
```

## Scenario 2: Use already existing Semgrep and Coverage outputs

This is ideal if you’ve already generated these files in a previous step of a CI/CD pipeline. Just specify the following parameters:
```
  -s SEMGREP_JSON_FILE, --semgrep_json_file SEMGREP_JSON_FILE
                        Path to the Semgrep JSON file
  -c COVERAGE_JSON_FILE, --coverage_json_file COVERAGE_JSON_FILE
                        Path to the Coverage JSON file
```

Example command:
```shell
vulncov -s semgrep_vulns.json -c coverage.json 
```

### Generating *compatible* Coverage scans

Note that you need to run coverage with the [dynamic context](https://coverage.readthedocs.io/en/latest/contexts.html#dynamic-contexts) enabled. To do this, create a `coverage.cfg` file with the following content:

```
[run]
dynamic_context = test_function
```

Then run the coverage specifying the `--rcfile` like this:

```shell
coverage run -m pytest demo/tests/ --rcfile=coverage.cfg
```

Finally, to generate the JSON, make sure to add the `--show-contexts` option, as shown below:
```shell
coverage json -o coverage.json --omit=*/tests/* --show-contexts
```

If you give `vulncov` a coverage file without contexts enabled, it will fail gracefully.

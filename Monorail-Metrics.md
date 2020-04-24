Monorail metrics are baked into how the CLI operates and you do not need to implement this yourself. The following metrics (will soon be) tracked for every run of the CLI as long as the user has consented. Because of this, the metric provided are not a whole picture so do not treat them as such. They are a snapshot.

Work is underway to update the metrics to reflect which project type is being run but the future is what is presented here. These will be queryable in Mode on the `monorail_app_cli_command_2` schema

|Name  |  Type  | Allow null? | Description |
|------|--------|-------------|-------------|
|id|int|False| instance ID used to identify one run from another
|partner_id|int|True| partner identifier to try and help specific partners if they are seeing more errors
|args|String|False| command line arguments that are passed to the CLI
|project_type|string|True| The project type that the CLI is operating on [ rails | node | scripts ]
|time_start|timestamp|False| when the command was started
|time_end|timestamp|False| when the command finished
|run_time|float|False| how long the command took to run
|success|bool|False| if the command exited with a successful status
|error_message|String|True| If the command was aborted, the stacktrace is captured here so that we can track bugs
|api_key|string|True| API key from the project that is being operated on.
|cli_sha|string|False| command line version
|uname|string|False| host and architechture
|metadata|string|True| any extra data that each project type might want to send along
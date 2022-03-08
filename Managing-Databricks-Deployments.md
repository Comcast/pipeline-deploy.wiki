## Usage
```
pipeline-deploy databricks [OPTIONS]

Options:
  --diff                    Display the difference between two files.
  --exclude-jobs TEXT       A wildcard filter of jobs to exclude by job name.
  --exclude-notebooks TEXT  A wildcard filter of notebooks to exclude by
                            notebook path.
  --group-name TEXT         The name of group to be given management
                            permissions for all created tasks.
  --include-jobs TEXT       A wildcard filter of jobs to include by job name.
  --include-notebooks TEXT  A wildcard filter of notebooks to include by
                            notebook path.
  --jobs-dir PATH           Directory containing JSON configuration files.
                            [required]
  --notebooks-dir PATH      Directory containing notebook files.  [required]
  --remote-path TEXT        The target path where all notebooks will be
                            imported. Default: /
  --owner TEXT              The e-mail address of the owner for jobs to
                            manage.
  --prefix TEXT             A prefix to add to all job names.
  --skip-restart            Skip streaming job restarts. If a dependency has
                            changed for a streaming job, the job will not be
                            restarted.
  --debug                   Debug Mode. Shows detailed logging information.
  --dry-run                 Dry Run Mode. Shows full changes but doesn't
                            actually execute.
  --profile TEXT            CLI connection profile to use. The default profile
                            is "DEFAULT".
  -h, --help                Show this message and exit.
```

## Example

```
pipeline-deploy databricks --exclude-jobs=test* --exclude-jobs=temp* --jobs-dir=./jobs --notebooks-dir=./notebooks
```
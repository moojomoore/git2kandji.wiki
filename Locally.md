# Local Examples
You will either need to configure environment variables or pass in arguments. The following shows it with passing in arguments like `--only-scripts`.

## Basic Usage with Script
`python3 git2kandji.py --subdomain accuhive --region us --token abcd1234`

## Example with Only Updating Scripts
`python3 git2kandji.py --subdomain accuhive --region us --token abcd1234 --only-scripts`

## Example with Only Updating Profiles
`python3 git2kandji.py --subdomain accuhive --region us --token abcd1234 --only-profiles`

## Example with Passing Different Values
`python3 git2kandji.py --subdomain accuhive --region us --token abcd1234 --only-scripts --delete --log-level DEBUG`

# Local Examples with Environment Variables
You will either need to configure environment variables or pass in arguments. The following shows it with environment variables. Arguments passed into the script will always override environment variables.
```bash
export INPUT_KANDJI_SUBDOMAIN=accuhive
export INPUT_KANDJI_REGION=us
export INPUT_KANDJI_TOKEN=abcd1234
export INPUT_DELETE=true
```
The script will then look for the environment variables when ran:
`python3 git2kandji.py`


### Defining `NODE_ENV` and `GNOSIS_ENV`

These are the only required variables that are needed to setup the interface.

Without these env-variables the interface starts in local-dev mode.

Desired Environment|`NODE_ENV`|`GNOSIS_ENV`
-------------------|----------|------------
Local Development | _None_ or `development` | _None_ or `local`
Development Environment | `development` | `development`
Staging Environment | `production` | `staging`
Production Environment | `production` | `production`

### Overwriting configuration entries using `GNOSIS_CONFIG` and `GNOSIS_INTERFACE`

If you require dynamic or secret variables inside your configurations, you can define `--env` variables that should be passed to webpack that will be used when building, you can use these to overwrite the loaded configuration.

Examples:
With a custom gnosisdb host that was determined dynamically or should not be exposed in your source control:

```
webpack -p \
  --config webpack.config.prod.js \
  --env.GNOSIS_CONFIG.gnosisdb.host=secrethost
```


With a custom gnosisdb and a custom collateralToken:

```
webpack -p \
  --config webpack.config.prod.js \
  --env.GNOSIS_CONFIG.gnosisdb.host=secrethost \
  --env.GNOSIS_INTERFACE.collateralToken.address=0x123
```

See here for all configuration entries: [[Configuration]]


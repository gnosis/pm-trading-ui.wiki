## Build System
We're using Travis-CI to build the Gnosis Management Interface, as such several travis-ci specific env-variables are expected:

* `BUILD_NUMBER` - incremental number to be able to discard older versions localStorage
* `TRAVIS_BRANCH` - passes the git branch from which the build was triggered, passing `release/.*` or `master` results in _production_ builds, while everything else will automatically build as _development_ builds. Furthermore indicates the branch which whitelist to use:
  * `release/.*` will use production whitelist
  * `master` will use staging whitelist
  * anything else will use development whitelist

To alter these settings, take a look at `webpack.config.dev.js` or `webpack.config.prod.js`

## Configuration via Env Variables
* `GNOSISDB_URL` - complete url to the GnosisDB you want to use
* `ETHEREUM_URL` - complete url to Ethereum Network/Node you want to use

## Integrations
* `INTERCOM_ID` - pass intercom client id, activates our [intercom integration](https://www.intercom.com/) (used for Olympia)
* `RAVEN_ID` - pass sentry.io client id, actives our [sentry.io integration](https://www.sentry.io./)

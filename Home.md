Boxxspring Worker gem
=======================

## Releases
- 2.0.0 (upcoming): Not initialize Boxxspring::Worker.configuration.logger in each environment. Instead, `logger` is an instance method in Boxxspring::Worker::Base, requires REMOTE_LOGGER environment variable to the workers, e.g. `logs2.papertrailapp.com:48686`.

- 1.1.4: Distribution Activity, `operation` helper method.
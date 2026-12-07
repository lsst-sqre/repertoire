# Change log

Repertoire is versioned with [semver](https://semver.org/).
Dependencies are updated to the latest available version during each release, and aren't noted here.

Repertoire is designed to be deployed via its [Phalanx](https://phalanx.lsst.io/) chart.
The interface between the service and its chart is internal and may change freely in minor and patch releases.
A change will only be considered backwards-incompatible if it results in backwards-incompatible changes for clients or requires changes to the Phalanx `values.yaml` files.

Find changes for the upcoming release in the project's [changelog.d directory](https://github.com/lsst-sqre/repertoire/tree/main/changelog.d/).

<!-- scriv-insert-here -->

<a id='changelog-4.0.0'></a>
## 4.0.0 (2026-12-07)

### Backwards-incompatible changes

- Use HTTPX2 instead of HTTPX in the Repertoire client. Callers that pass in an existing client must now pass in an HTTPX2 client, and tests that mock out the Repertoire results must now use pytest-httpx2 and its `httpx2_mock` fixture instead of using the `respx_mock` fixture directly. See the [testing documentation](https://repertoire.lsst.io/user-guide/testing.html) for more details.

<a id='changelog-3.1.0'></a>
## 3.1.0 (2026-10-20)

### New features

- Add an optional human-readable database description to InfluxDB discovery information.

<a id='changelog-3.0.1'></a>
## 3.0.1 (2026-09-30)

### Bug fixes

- Correctly populate the `internal` flag on quota rules when building service discovery information.
- Remove `RepertoireSettings.from_file` and the client dependency on pyyaml. Technically, this is a backwards-incompatible change, but this method was never used outside of Repertoire.
- Do not support `quotaRules` in service discovery rules for UI services. Gafaelfawr's quota support is not designed for UI services.

<a id='changelog-3.0.0'></a>
## 3.0.0 (2026-09-22)

### Backwards-incompatible changes

- Change service rules to be mappings of service type to service name to rule instead of lists of rules with service type and service name as an attribute. This allows selective additions and overrides of service rules in per-environment values files, since Helm deals with dictionaries much more smoothly than lists.
- Change `subdomainRules` to `subdomainOverrides` in the configuration and include only the URL templates that may need to change based on whether the service is running in a subdomain. This removes the need to duplicate all of the other service discovery information.
- Do not forbid extra attributes when validating the `RepertoireSettings` module. This allows it to be used to parse the Phalanx Repertoire values file without removing the attributes used to configure the service but irrelevant to the builder.

### New features

- Add additional information about the local Phalanx environment to the Repertoire configuration and service discovery output as the new top-level ``environment`` key. Add a new `environment` method to `DiscoveryClient` that returns that information if it is available. The `environmentName` configuration option and `environment_name` method are now deprecated in favor of `environment`.
- Add an optional `title` attribute, holding a short human-readable service description, to service rules and service discovery information. Add a corresponding optional `hips.title` configuration setting for the synthesized HiPS service.
- Add an optional `docsUrl` setting for service rules and for HiPS, and a correponding optional `docsUrl` field for services in the service discovery information. This field points to the documentation for the service.
- Add an optional `requiredScopes` setting for service rules and for HiPS, and a corresponding optional `requiredScopes` field for services in the service discovery information. This field lists the scopes required to access the service. All listed scopes must be satisfied.
- Add an optional `quota_labels` key to services in service discovery and a corresponding `quotaLabels` config option for service rules and HiPS configuration. This holds a mapping of Gafaelfawr quota label names for that service to metadata about what that quota label is used for. The initial metadata is only a `title` attribute with a short description and an optional `internal` flag. This allows consumers such as Squareone to map services to quota labels and show users their quota limits in context.
- Add an optional `obscore_config` attribute to the dataset records in service discovery and a corresponding `obscore_configs` configuration setting. If set, this is a URL to the ObsCore exporter configuration for that dataset.
- Add an `obscore_config_for` method to `DiscoveryClient` to get the URL to the ObsCore exporter configuration for a given dataset.

<a id='changelog-2.1.0'></a>
## 2.1.0 (2026-07-17)

### New features

- Add `vs:DataResource` records to the IVOA publishing registry.
- Add per-dataset TAP `CatalogResource` records to the IVOA publishing registry.
- Add configurable facility and subject defaults to IVOA registry records, and per-record instrument support to `CatalogResource` records.
- Add configurable additional TAP output formats to allow declaring VOParquet support.
- Add VO-standard `type`, `contentLevel` and `subject` keywords to all publishing registry records.
- Add VOSI capabilities and availability endpoints to SODA.

### Bug fixes

- Add the column index auto-increment flag to Felis schema creation to preserve column order for IVOA clients such as the Portal Aspect.
- Change the `Authority` record in the IVOA publishing registry to use `organisation.title` rather than `repository_name`.
- Change the type of the SODA service to `vs:DataService`.

<a id='changelog-2.0.0'></a>
## 2.0.0 (2026-06-11)

### Backwards-incompatible changes

- Replace the Helm configuration parameter `ivoaRegistry.pathPrefix` with `ivoaRegistry.path`, which specifies the full path to the URL at which the registry is served (if enabled). This allows full control of the path in Phalanx configuration, instead of having to change the last component in the Repertoire source.

### New features

- Add a `local` flag to InfluxDB service discovery information, defaulting to false for backward compatibility. This flag indicates whether the InfluxDB database is located in the same Phalanx environment as the Repertoire server being queried.
- Add an optional `local` parameter to `DiscoveryClient.influxdb_databases` that, if given, restricts the results to only local or non-local databases.
- Include internal services in the Nublado service discovery information. Users should not use this portion of service discovery, but making it available to notebooks aids in writing test notebooks for internal services such as [Semaphore](https://semaphore.lsst.io/) and [Gafaelfawr](https://gafaelfawr.lsst.io/).

<a id='changelog-1.0.0'></a>
## 1.0.0 (2026-06-04)

### New features

- Add support for publishing IVOA registry entries for the Group Membership Service v1.0.

### Bug fixes

- Do not include IVOA registry information in the JSON discovery results. Since the IVOA service name is effectively an enum, the client will otherwise reject discovery information that includes services newer than the ones it knew about.
- When loading TAP schema, tell Felis to use the fully-qualified key name for the `key_id` field. This fixes schema loading when there are overlaps between the foreign key names.
- Ensure a GMS record includes a URL rule with the correct IVOA standards ID.
- Ensure each data service registers only one URL for a given IVOA standards ID so that the generated IVOA Registry information is predictable and unambiguous.

<a id='changelog-0.13.1'></a>
## 0.13.1 (2026-05-26)

### Bug fixes

- Update Felis to add support for TAP schemas that include other TAP schemas with relative URLs. This feature is used by the new DP2 schemas.

<a id='changelog-0.13.0'></a>
## 0.13.0 (2026-05-15)

### New features

- Add optional support for serving an IVOA OAI-PMH 2.0 Publishing Registry at the `/discovery/ivoa` endpoint. The initial registry support can publish TAP, SODA, and SIAv2 capabilities with VOSI sub-capabilities.
- Add an optional `ivoa_registry` field to the dataset rules (`DatasetRule`, `SiaDatasetRule`) for per-dataset registry metadata (endpoint URLs, standard IDs, access rights)
- Add registry models (`TapRegistryEntry`, `SodaRegistryEntry`, `SiaRegistryEntry`, `SiaDatasetRegistryEntry`) to the client package for use in Phalanx configuration.

<a id='changelog-0.12.1'></a>
## 0.12.1 (2026-04-09)

### Other changes

- Relax the dependency on Safir in rubin.repertoire to allow Safir 15.0.0.

<a id='changelog-0.12.0'></a>
## 0.12.0 (2026-03-04)

### New features

- Allow unauthenticated cross-site requests for the basic discovery information from any origin (but do not allow cross-site requests for any other routes).

<a id='changelog-0.11.0'></a>
## 0.11.0 (2026-02-26)

### New features

- Fetch service discovery information again after a cache timeout period, defaulting to five minutes. This allows running Repertoire clients to slowly converge on the current state without restarting, while still minimizing unnecessary network traffic.
- Users of the Repertoire client may provide a structlog logger, which will be used to log debug information about feetching discovery data and warnings when refresh of cached data fails. If a logger is not provided, a default structlog logger will be used.
- Add an `initialize` method to `discovery_dependency` to set the structlog logger to the configured logger for the application.

### Bug fixes

- Make `docsUrl` an optional attribute for a dataset. Some internal datasets may not have meaningful documentation sites.
- Fix failure in downloading TAP schemas from Google Cloud Storage when the version contains a slash.

<a id='changelog-0.10.0'></a>
## 0.10.0 (2026-02-03)

### New features

- When creating TAP schema databases, pass the index number of each schema down to Felis so that the `schema_index` parameter is set based on the order of schemas in the Repertoire configuration.

<a id='changelog-0.9.0'></a>
## 0.9.0 (2026-01-28)

### New features

- Add `DiscoveryClient.environment_name` and a corresponding `environmentName` configuration setting to provide a human-readable name for the local Phalanx environment. Callers should be aware that this method may return `None` if no name is defined.

### Bug fixes

- In the FastAPI Repertoire client dependency, recreate the client if the underlying HTTPX client from the Safir dependency has changed. This case will not generally arise in production but fixes problems in test suites that repeatedly recreate the underlying HTTPX client pool.
- Suppress discovery values equal to their defaults. This ensures that discovery output is less cluttered with, for example, empty `versions` keys when viewed in a web browser.

<a id='changelog-0.8.0'></a>
## 0.8.0 (2026-01-05)

### Backwards-incompatible changes

- TAP schema configuration now requires `databaseUrl` instead of individual `database` and `databaseUser` fields.

<a id='changelog-0.7.0'></a>
## 0.7.0 (2025-12-15)

### New features

- Add configuration for known TAP servers and their schema information. Currently, this is not used for discovery information, only for schema management.
- Add a new command-line tool to update a `TAP_SCHEMA` database using the new configuration information and [Felis](https://felis.lsst.io/).

<a id='changelog-0.6.1'></a>
## 0.6.1 (2025-12-04)

### Bug fixes

- Use updated Safir so that app metrics won't break the app in rare situations if the underlying Kafka infrastructure is down.

### Other changes

- Repertoire is now tested with Python 3.14 as well as 3.12 and 3.13.

<a id='changelog-0.6.0'></a>
## 0.6.0 (2025-10-17)

### Backwards-incompatible changes

- Move all data services in the discovery results model under datasets in a new per-dataset `services` key and eliminate the `data` key under the `services` top-level key.
- Move the HiPS list URL for a dataset into a new `hips` service under `services`, instead of a separate `hips_list` key directly under the dataset.

### New features

- Add new `list_influxdb_with_credentials` method to `RepertoireBuilderWithSecrets` to return all InfluxDB databases with credentials.
- Add new route `/discovery/influxdb` that returns connection information with credentials for every InfluxDB database known to Repertoire.
- Mark `description` and `docs_url` as optional for datasets in the service discovery model so that the same model can be used to parse the restricted output for Nublado. These fields remain mandatory in the Repertoire configuration, so in practice will always be present. This simplifies creation of mock data for service test suites.
- Allow the `services` key to be omitted in the service discovery model to simplify the creation of mock data for service test suites.
- Publish multi-platform images that support both linux/amd64 and linux/arm64.

<a id='changelog-0.5.0'></a>
## 0.5.0 (2025-10-03)

### Backwards-incompatible changes

- Add new mandatory `docsUrl` field for datasets in the Repertoire configuration, which is copied to the `docs_url` field in the per-dataset discovery information.

### New features

- Add new client method `build_nublado_dict`, which returns a stripped-down version of service discovery information in dictionary form suitable for JSON encoding. This will be used for service discovery inside [Nublado](https://nublado.lsst.io/) containers. The format is designed to maximize the chance it will continue working with old software stacks.
- Add client support for Python 3.12.

### Other changes

- Log a metrics event each time an authenticated user retrieves InfluxDB database credentials.

<a id='changelog-0.4.0'></a>
## 0.4.0 (2025-09-25)

### Backwards-incompatible changes

- Rename client methods `url_for_data_service`, `url_for_internal_service`, and `url_for_ui_service` to `url_for_data`, `url_for_internal`, and `url_for_ui`. These names are a bit more ambiguous, but less likely to make code lines obnoxiously long.
- Include InfluxDB connection information other than authentication credentials in the main discovery response rather than only a URL to the authenticated route. Put the URL to the authenticated route in a new `credentials_url` key.
- Add new client method `influxdb_connection_info` that returns only public connection information. Add new client method `influxdb_credentials` that requires a token argument and returns the full connection information including credentials.
- Remove client method `get_influxdb_connection_info` in favor of the new `influxdb_connection_info` client method.

### New features

- Add optional API versions to the configuration for data and internal services and include API versions in the discovery information. Each API version, if configured, is a mapping to an object containing the URL and the optional IVOA standardID.
- Add new client methods `versions_for_data` and `versions_for_internal` that list the available versions for data and internal services.
- Add an optional `version` argument to client methods `url_for_data` and `url_for_internal` to get the URL of a specific API version instead of the default URL.

### Bug fixes

- Accept and ignore a `sentry.enabled` key in the server configuration. This allows Phalanx configuration for Sentry to be added without failing on the unexpected configuration key.

<a id='changelog-0.3.0'></a>
## 0.3.0 (2025-09-23)

### Backwards-incompatible changes

- Add a `DiscoveryClient.aclose` method to cleanly shut down the internal HTTPX async client if one was not passed into the constructor. Users of the Repertoire client who do not use the FastAPI dependency and do not provide an HTTPX client to the `DiscoveryClient` constructor should call this method when they are done using the client.

### New features

- Add HiPS to the Repertoire configuration and use it to generate HiPS list URLs for every dataset with associated HiPS discovery information.
- Add support for generating a per-dataset HiPS list file on a separately-configurable route from the main Repertoire path prefix. The list file is assembled from HiPS properties files retrieved via HTTP, authenticated by a Gafaelfawr token.
- Add support for generating a separate HiPS list file for a single dataset on a legacy route.
- Add `rubin.repertoire.register_mock_discovery`. This function mocks service discovery results and is intended for use in test suites of applications that use the Repertoire client.
- Add a FastAPI dependency, `rubin.repertoire.discovery_dependency`, as the recommended way for FastAPI applications to manage a service discovery client.
- Support Slack and Sentry serialization with additional context in all of the exceptions raised by the Repertoire client.
- Add optional support for reporting exceptions to Sentry.

### Bug fixes

- Add upper major version bounds on the rubin-repertoire dependencies to ensure a human checks compatibility before allowing updates.

<a id='changelog-0.2.0'></a>
## 0.2.0 (2025-09-10)

### Backwards-incompatible changes

- Change the input configuration for datasets to be a mapping of dataset label to metadata instead of a list, and add a mandatory `description` field for datasets.
- Change the model for discovery information to return datasets as a mapping of label to metadata instead of a list of mappings with `name` keys.
- Add new `availableDatasets` configuration parameter to list the datasets available in a given environment, allowing that list to be separated from shared metadata about all available datasets.
- Rename the `urls` field of discovery information to `services`.
- Convert the values of the `data`, `internal`, and `ui` mappings to be full objects, moving the URL into the `url` field of that object. This creates room for additional fields in the future.
- Rename `RepertoireBuilder.build` to `RepertoireBuilder.build_discovery` now that there are multiple types of information that the builder can build.

### New features

- Add `RepertoireBuilder.build_influxdb` to construct InfluxDB discovery information, and a new class, `RepertoireBuilderWithSecrets`, with method `build_influxdb_with_credentials`, to build InfluxDB discovery information including credentials.
- Add a new route, `/discovery/influxdb/{database}`, that returns InfluxDB discovery information with credentials. This route will be protected by Gafaelfawr authentication.
- Add corresponding models and client methods `influxdb_databases` and `get_influxdb_connection_info` to retrieve the new information.
- Add the `description` field to the model for datasets.
- Add an optional `openapi` key to service information for data and internal services, which contains a URL for the OpenAPI JSON schema if set. Add support for that field to the corresponding service generation rules.

<a id='changelog-0.1.0'></a>
## 0.1.0 (2025-09-08)

Initial release with support for a single data and service discovery endpoint and a client that can return Phalanx applications, datasets, and URLs for internal, data, and UI services.

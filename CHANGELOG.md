# Change Log

All notable changes to the Zowe Client Python SDK will be documented in this file.

## Recent Changes

### Enhancements

### Bug Fixes

- Updated the `zos_files` README, root README, and `SampleFiles.py` to use non-deprecated methods. The `zos_files` README example for creating a data set now passes a `DatasetOption` instead of a dict, which previously raised an `AttributeError`. [#336](https://github.com/zowe/zowe-client-python-sdk/issues/336)
- Fixed an issue where requests for data sets, members, jobs, and USS files with `#` in their name could fail on direct z/OSMF connections because the `#` was not encoded in the request URI. The `#` character is now encoded for every session, not only when connecting through API ML. [#423](https://github.com/zowe/zowe-client-python-sdk/pull/423)

## `1.0.0-dev28`

### Enhancements

- **Breaking**: Updated the `ConfigFile.autodiscover_config_dir` method to skip config files in world-writable directories and in directories that are not trusted. [#405](https://github.com/zowe/zowe-client-python-sdk/pull/405)
  - These checks can be bypassed with the `ZOWE_CONFIG_ALLOW_WORLD_WRITABLE` and `ZOWE_CONFIG_ALLOW_UNTRUSTED_DIRS` environment variables.
  - In CI environments, the trusted directory check is skipped.
  - The trust checks apply to the current directory and locations inside the user's home directory. Trusted directories can be stored in `trustedProjectDirs` in Zowe CLI's `~/.zowe/settings/imperative.json`.
  - Users can be prompted interactively to trust a config directory by passing `trust_prompt_fn` to the `ProfileManager` or `ConfigFile` classes.

### Bug Fixes

## `1.0.0-dev27`

### Enhancements

- Allowed the profile manager to only validate schemas at the project level with the new `validate_only_project_config` parameter. [#393](https://github.com/zowe/zowe-client-python-sdk/pull/393)
- Updated the minimum Python version to 3.11. [#418](https://github.com/zowe/zowe-client-python-sdk/pull/418)

### Bug Fixes

- Fixed `_encode_uri_path_for_uss` and `_encode_uri_path_for_zos` double-encoding paths that were already percent-encoded. Encoded paths are now normalized and validated, but not encoded again. [#415](https://github.com/zowe/zowe-client-python-sdk/pull/415)
- **Breaking**: Removed support for loading a JSON schema from a remote `http(s)://` URL via the `$schema` config property. Local schema files are still supported. [#412](https://github.com/zowe/zowe-client-python-sdk/pull/412)
- Fixed secure `user`/`password` properties not being loaded for team-config profiles nested more than one level deep which caused 401 errors. [#411](https://github.com/zowe/zowe-client-python-sdk/pull/411)
- Redacted request headers and restricted log directory/file to owner-only access. [#404](https://github.com/zowe/zowe-client-python-sdk/pull/404)
- Fixed `Jobs.get_job_output_as_files` writing to a directory it never created, and made job output paths stay within the target directory. [#403](https://github.com/zowe/zowe-client-python-sdk/pull/403)
- Updated the `pyo3` dependency of the Secrets SDK for technical currency. [#399](https://github.com/zowe/zowe-client-python-sdk/pull/399)
- Updated the `secrets_core` dependency of the Secrets SDK to Zowe CLI 8.35.1 and pinned it to a commit for reproducible builds. [#407](https://github.com/zowe/zowe-client-python-sdk/pull/407)
- Updated the `Tso.issue_command` SDK method to accept a `command_timeout` parameter and raise a `TimeoutError` if the "TSO PROMPT" message is not received within that time, preventing the method from looping indefinitely. [#406](https://github.com/zowe/zowe-client-python-sdk/pull/406)
- Fixed URI-encoding of USS paths, dataset/job names, and zFS file system names to match what z/OSMF and API-ML actually require. Also fixed `Console.issue_command`/`get_response` corrupting URLs when the host or base path contains `defcn`. [#408](https://github.com/zowe/zowe-client-python-sdk/pull/408)

## `1.0.0-dev26`

### Bug Fixes

- Downgraded the `jsonschema` dependency of the Core SDK for Python versions older than 3.14 to remove Rust dependency. [#390](https://github.com/zowe/zowe-client-python-sdk/pull/390)
- Updated the `requests` dependency of the Core SDK for technical currency. [#390](https://github.com/zowe/zowe-client-python-sdk/pull/390)

## `1.0.0-dev25`

- Support responseTimeout profile property for z/OSMF operations. [#369](https://github.com/zowe/zowe-client-python-sdk/pull/369)

### Enhancements

- Clarification of return types for `DatasetListResponse` and `USSListResponse`. [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)
- Added `USSFiles.retrieve_content` as a substitution of `USSFiles.get_content` and `USSFiles.get_content_streamed`, `USSFiles.perform_download` as a substitution of `USSFiles.download`, `USSFiles.perform_upload` as a substitution of `USSFiles.upload`, `Datasets.retrieve_content` as a substitution of `Datasets.get_content` and `Datasets.get_binary_content`, `Datasets.perform_download` as a substitution of `Datasets.download` and `Datasets.download_binary`, `Datasets.perform_upload` as a substitution of `Datasets.upload`. [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)
- Added `ContentType` enum class to distinguish between data types to submit / retrieve. [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)
- Added binary USS files upload and write. [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)
- Added `USSFiles.get_file_tag` function. [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)

### Bug Fixes

- Added support for the `file_encoding` and `receive_encoding` to the `USSFiles.get_content`, `USSFiles.get_content_streamed`, and `USSFiles.download` functions. [#375](https://github.com/zowe/zowe-client-python-sdk/issues/375), [#380](https://github.com/zowe/zowe-client-python-sdk/pull/380)
- Updated the `urllib3` dependency of the Core SDK for technical currency. [#381](https://github.com/zowe/zowe-client-python-sdk/pull/381)
- Fixed bug where `Tso.issue_command` method sometimes returned "READY" message without command output. [#386](https://github.com/zowe/zowe-client-python-sdk/pull/386)

## `1.0.0-dev24`

### Enhancements

- Added z/OSMF Workflows functionality. [#372](https://github.com/zowe/zowe-client-python-sdk/pull/372)
- Replaced the `commentjson` package with the `json5` package to support block comments.  [#374](https://github.com/zowe/zowe-client-python-sdk/pull/374)

### Bug Fixes

- Added support for the `encoding` option to the `USSFiles.upload` function. [#372](https://github.com/zowe/zowe-client-python-sdk/pull/372)

## `1.0.0-dev23`

### Enhancements

- Removed the `suppress_config_file_warnings` parameter from individual functions. [#365](https://github.com/zowe/zowe-client-python-sdk/issues/365)
- Introduced the class-wide property `suppress_config_file_warnings` to control configuration file warnings. [#365](https://github.com/zowe/zowe-client-python-sdk/issues/365)

### Bug Fixes

- Fixed missing and incorrect type annotations. [#321](https://github.com/zowe/zowe-client-python-sdk/issues/321)
- Updated the `pyo3` dependency of the Secrets SDK for technical currency. [#355](https://github.com/zowe/zowe-client-python-sdk/pull/355)
- Updated the `urllib3` dependency of the Core SDK for technical currency. [#370](https://github.com/zowe/zowe-client-python-sdk/pull/370)

## `1.0.0-dev22`

### Enhancements

- Turning off logger at the class-constructor level [#316](https://github.com/zowe/zowe-client-python-sdk/issues/316)
- Added support for commonly used environmental variables, like `REQUESTS_CA_BUNDLE` and `CURL_CA_BUNDLE`. [#346](https://github.com/zowe/zowe-client-python-sdk/issues/346)

### Bug Fixes

- Fixed the inconsistent use of the SDK name across SDKs in all files. [#328](https://github.com/zowe/zowe-client-python-sdk/issues/328)
- Updated the sample scripts in readmes to stop using methods that were deprecated in [#276](https://github.com/zowe/zowe-client-python-sdk/issues/276). [#336](https://github.com/zowe/zowe-client-python-sdk/issues/336)

## `1.0.0-dev21`

### Bug Fixes

- Fixed Core SDK package referencing a non-existent version of Secrets SDK.

## `1.0.0-dev20`

### Enhancements

- *Breaking*: Update method return types to use custom classes for REST API responses [#89] (https://github.com/zowe/zowe-client-python-sdk/issues/89)

## `1.0.0-dev19`

### Enhancements

- Supported for doc string enforcer [#309] (https://github.com/zowe/zowe-client-python-sdk/issues/309)

- Add type annotations for all methods [#280] (https://github.com/zowe/zowe-client-python-sdk/issues/280)

- *Breaking*: Revised function names in `Logger` class and `files` class into snake_case. Enabled pylint rule to enforce function case. [#315] (https://github.com/zowe/zowe-client-python-sdk/issues/315)

- Added checks and auto addition for license headers on workflow. [#293] (https://github.com/zowe/zowe-client-python-sdk/issues/293)

### Bug Fixes

## `1.0.0-dev18`

### Enhancements

- Included support for `AUTH_TYPE_CERT_PEM` and `AUTH_TYPE_NONE` in `session` [#291] (https://github.com/zowe/zowe-client-python-sdk/issues/291) and [#296] (https://github.com/zowe/zowe-client-python-sdk/issues/296)

- Updated doc strings for all functions to be consistent [#279] (https://github.com/zowe/zowe-client-python-sdk/issues/279)

- *Breaking*: Added Support for turning off loggers. Replaced `setLoggerLevel` in Logger class with `setAllLoggerLevel` [#278] (https://github.com/zowe/zowe-client-python-sdk/issues/278)

### Bug Fixes

- Fixed a bug on `create` in `Datasets` where the target dataset gets created with a different block size when `like` is specified [#295] (https://github.com/zowe/zowe-client-python-sdk/issues/295)

- Fixed a bug on `logger` that it would affect all Python application loggers. [#314] (https://github.com/zowe/zowe-client-python-sdk/issues/314)

## `1.0.0-dev17`

### Enhancements

### Bug Fixes

- Fixed a bug on `_create_custom_request_arguments` where changes on `custom_args` will stay after the function returns [#299](https://github.com/zowe/zowe-client-python-sdk/issues/299)

## `1.0.0-dev16`

### Enhancements

- Renamed Python SDK bundle [#286](https://github.com/zowe/zowe-client-python-sdk/issues/286)
- Added logger class to core SDK [#185](https://github.com/zowe/zowe-client-python-sdk/issues/185)
- Added classes for handling `Datasets`, `USSFiles`, and `FileSystems` in favor of the single Files class. [#264](https://github.com/zowe/zowe-client-python-sdk/issues/264)
- Refactored tests into proper folders and files and add more tests [#265](https://github.com/zowe/zowe-client-python-sdk/issues/265)
- **Breaking:** Standardized `response` outputs based on `Content-Type`. [#266](https://github.com/zowe/zowe-client-python-sdk/issues/266)
- Refactored `create` function in `Datasets` class to accept `DatasetOptions` class as parameters. [#214] (https://github.com/zowe/zowe-client-python-sdk/issues/214)

### Bug Fixes

- Fixed truncated responses when issuing TSO commands [#260](https://github.com/zowe/zowe-client-python-sdk/issues/260)
- Fixed a bug on `upload_file_to_dsn` where it would not properly convert line endings on Windows. [#104](https://github.com/zowe/zowe-client-python-sdk/issues/104)

## `1.0.0-dev15`

### Bug Fixes

- Fixed error when issuing TSO commands [#255](https://github.com/zowe/zowe-client-python-sdk/issues/255)

## `1.0.0-dev14`

### Enhancements

- Added method `Files.download_uss` to download USS files to disk
- Added support to `Tso` class for loading TSO profile properties

### Bug Fixes

- Fixed `Files.download_dsn` and `Files.download_binary_dsn` failing to write contents to disk [#179](https://github.com/zowe/zowe-client-python-sdk/issues/179)
- Fixed `Files.delete_data_set` and `Files.list_dsn_members` so they encode URLs correctly
- Fixed `Files.upload_to_uss` displaying an unclosed file warning
- Fixed loading environment variables when there is no schema file in current directory

## `1.0.0-dev13`

### Enhancements

- Next Breaking: Updated core SDK method `RequestHandler.perform_streamed_request` to return response object instead of raw buffer. [#245](https://github.com/zowe/zowe-client-python-sdk/pull/245)

### Bug Fixes

- *Breaking*: Replaced `datasets` in function names with `data_sets` as a standard. [#83] (https://github.com/zowe/zowe-client-python-sdk/issues/83)
- *Breaking*: Made unnecessary public variables to private [#83] (https://github.com/zowe/zowe-client-python-sdk/issues/83)
  - `profile_manager._appname -> profile_manager.__appname`
  - `profile_manager._show_warnings -> profile_manager.__show_warnings`
  - `... and others ...`
- Fixed `Files.create_data_set` to accept "FBA", "FBM", "VBA", "VBM" as valid recfm [#240](https://github.com/zowe/zowe-client-python-sdk/issues/240)
- Fixed an issue with `Jobs.list_jobs` user correlator parameter [#242](https://github.com/zowe/zowe-client-python-sdk/issues/242)
- Fixed default encoding for I/O operations to be UTF-8 on Windows [#243](https://github.com/zowe/zowe-client-python-sdk/issues/243)

## `1.0.0-dev12`

### Bug Fixes

- Fixed Secrets SDK requiring LD_LIBRARY_PATH to be defined when installed from wheel on Linux [#229](https://github.com/zowe/zowe-client-python-sdk/issues/229)
- Fixed 'issue_command' Console API function to provide custom console name [#231](https://github.com/zowe/zowe-client-python-sdk/issues/231)

## `1.0.0-dev11`

### Enhancements

- Added method to save secure profile properties to vault [#72](https://github.com/zowe/zowe-client-python-sdk/issues/72)
- Added method to save profile properties to zowe.config.json file [#73](https://github.com/zowe/zowe-client-python-sdk/issues/73)
- Added CredentialManager class to securely retrieve values from credentials and manage multiple credential entries on Windows [#134](https://github.com/zowe/zowe-client-python-sdk/issues/134)
- Added method to load profile properties from environment variables [#136](https://github.com/zowe/zowe-client-python-sdk/issues/136)
- Added validation of zowe.config.json file matching the schema [#192](https://github.com/zowe/zowe-client-python-sdk/issues/192)
- Added Secrets SDK for storing client secrets in OS keyring [#208](https://github.com/zowe/zowe-client-python-sdk/issues/208)
- Turned SDK APIs into context manager [#145](https://github.com/zowe/zowe-client-python-sdk/issues/145)

### Bug Fixes

- Fixed profile merge order to match Node.js SDK [#190](https://github.com/zowe/zowe-client-python-sdk/issues/190)
- Fixed issue for datasets and jobs with special characters in URL [#211](https://github.com/zowe/zowe-client-python-sdk/issues/211)
- Fixed exception handling in session.py [#213](https://github.com/zowe/zowe-client-python-sdk/issues/213)

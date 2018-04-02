The library exposes several types of commands. The following "global" options may be used in any command:

| long form | short form | parameter(s)   | effect                                     |
|-----------|------------|----------------|--------------------------------------------|
| --debug   | -d         | *none*         | show debug messages                        |
| --help    | -h         | *none*         | show command help                          |
| --silent  | -s         | *none*         | suppress console output                    |
| --config  | -c         | path           | load the config file from the given path   |
| --env     | -e         | path           | load the .env file from the given path     |

The help of the library can be viewed with either the `sapim -h` or `sapim --help` commands.

## Deployment commands

### Deploy manifest
`sapim deploy <manifest>`

Deploy API manager artifacts described by the given manifest. Can be used to deploy both proxies and key-value maps.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| manifest          | no       | The path to a manifest file (JSON or YAML).       |

Example: 

`sapim deploy my-service-manifest.yaml`

### Deploy all manifests
`sapim deploy-all <pattern>`

Deploy all the manifests matching the given glob pattern. This command simply expands the [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) and then iteratively calls the `sapim deploy <manifest>` command.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| pattern           | no       | The glob pattern to be expanded.                  |

Options:

| long form | short form | effect                                                    |
|-----------|------------|-----------------------------------------------------------|
| --force   | -f         | Continue execution even if one manifest deployment fails. |

Example: 

`sapim deploy-all *.yaml`

### Deploy proxy
`sapim deploy-proxy <directory> [placeholders...]`

Deploy the API proxy located in the given directory. No manifest file is needed. Instead, the directory contents are used to instantiate a template (if any placeholders are passed), then the contents are archived and uploaded to the API Manager.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| directory         | no       | The directory containing the proxy files.         |
| placeholders      | yes      | A list of placeholders of the form `name=value`   |

Example: 

`sapim deploy-proxy my-proxy-folder/ placeholder-1=value=1 placeholder-2=value-2`

## Template commands
### Apply template
`sapim apply-template <source_directory> <target_directory> [placeholders...]`

Applies a template by replacing the given placeholders. Can be done in place if the source and the target directories are the same.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| source_directory  | no       | The directory containing the template.            |
| target_directory  | no       | The directory where the results should be stored. |
| placeholders      | yes      | A list of placeholders of the form `name=value`   |

Options:

| long form | short form | effect                      |
|-----------|------------|-----------------------------|
| --clean   | -c         | cleans the target directory |

Example: 

`sapim apply-template template-folder/ target-folder/ placeholder-1=value=1 placeholder-2=value-2`

### Extract template from manifest
`sapim extract-template <manifest> [target_directory]`

Extracts a template from an already deployed proxy (described by the given manifest).

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| manifest          | no       | The path to a manifest file (JSON or YAML).       |
| target_directory  | no       | The directory where the results will be stored.   |

Options:

| long form | short form | effect                      |
|-----------|------------|-----------------------------|
| --clean   | -c         | Clean the target directory. |

Example: 

`sapim extract-template my-manifest.yaml target-folder/`

### Extract template from files
`sapim extract-template-proxy <source> <target> [placeholders...]`

Extract a template from an existing API proxy files located in the given directory.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| source            | no       | The directory containing the template.            |
| target            | no       | The directory where the results should be stored. |
| placeholders      | yes      | A list of placeholders of the form `name=value`   |

Options:

| long form | short form | effect                      |
|-----------|------------|-----------------------------|
| --clean   | -c         | Clean the target directory. |

Example: 

`sapim extract-template-proxy source-folder/ target-folder/ placeholder-1=value=1 placeholder-2=value-2`

## Build commands
### Package
`sapim package <manifest> [target_archive]`

Package the API proxy described by the given manifest into an archive.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| manifest          | no       | The path to a manifest file (JSON or YAML).       |
| target_archive    | no       | The path where the archive should be saved (including the archive name).   |

Example: 

`sapim package my-manifest-file.yaml`

### Package all manifests
`sapim package-all <pattern>`

Packages all the manifests matching the given glob pattern. This command simply expands the [glob pattern](https://en.wikipedia.org/wiki/Glob_(programming)) and then iteratively calls the `sapim package <manifest>` command. The name of the target archive is generated from the manifest file name.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| pattern           | no       | The glob pattern to be expanded.                  |

Options:

| long form | short form | effect                                                    |
|-----------|------------|-----------------------------------------------------------|
| --force   | -f         | Continue execution even if one operation fails.           |

Example: 

`sapim package-all src/**/*.yaml`

### Package proxy
`sapim package-proxy <directory> <target_archive> [placeholders...]`

Package the proxy located in the given directory. No manifest file is needed. Instead, the directory contents are used to instantiate a template (if any placeholders are passed), then the contents are archived.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| directory         | no       | The directory containing the proxy files.         |
| target_archive    | no       | The path where the archive should be saved (including the archive name).   |
| placeholders      | yes      | A list of placeholders of the form `name=value`   |

Example: 

`sapim package-proxy source/ target.zip placeholder-1=value=1 placeholder-2=value-2`

## Misc commands

### Download proxy
`sapim download-proxy <proxy_name> <target_directory>`

Download an already existing API proxy from the API Portal and stores the result in the specified directory.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| proxy_name        | no       | The name of the API Proxy in the API Portal.      |
| target_directory  | no       | The directory where the results will be stored.   |

Options:

| long form | short form | effect                      |
|-----------|------------|-----------------------------|
| --clean   | -c         | Clean the target directory. |

Example: 

`sapim download-proxy my-api-manager-proxy target/`

### Upload proxy
`sapim upload-proxy <archive>`

Upload an API proxy as an archive to the API Portal.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| archive           | no       | Path towards an API Proxy zip file.               |

Example: 

`sapim upload-proxy my-archive.zip`

### Configure
`sapim config`

Create a `.sapim` configuration file. Prompts will be shown to input the host, user, password and proxy.

Options:

| long form | short form | effect                           |
|-----------|------------|----------------------------------|
| --force   | -f         | Overwrite any existing config.   |
| --global  | -g         | Create the file in the home dir. |

### Get proxy URL
`sapim get-proxy-url <name>`

Retrieves the base URL for the given proxy.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| name              | no       | The name of the API Proxy.                        |

Example: 

`sapim get-proxy-url my-proxy`

### Get manifest URL
`sapim get-manifest-url <path>`

Retrieves the base URL for the proxy described by the given manifest. The manifest is really only used to find out the API Proxy name.

Parameters:

| name              | optional | description                                       |
|-------------------|----------|---------------------------------------------------|
| path              | no       | The path towards the manifest file.               |

Example: 

`sapim get-manifest-url ./path/to/manifest.yaml`

### Get virtual host info
`sapim get-vhost-info`

Retrieves the information pertaining API Manager virtual host(s); without any options, retrieves the default vhost.

Options:

| long form | short form | parameter(s)   | effect                                     |
|-----------|------------|----------------|--------------------------------------------|
| --id      | -i         |  id            | Uses the given id to select the vhost.     |
| --all     | -a         | *none*         | Retrieves all the virtual hosts available. |

Examples: 

`sapim get-vhost-info`

`sapim get-vhost-info --id my-vhost-id`

`sapim get-vhost-info --all`


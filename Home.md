# sapim
> SAP API Manager Tools

A suite of tools for deploying and building SAP API Manager API proxies and key-value maps.

The library introduces two new concepts to the real of the SAP API Manager artefacts:
 - Manifests
 - Templates

### Manifests
Each API proxy can have an attached manifest. This is a file which stores some metadata related to the proxy itself.
The manifest can either be a JSON or a YAML file adhering to this [schema](https://github.com/serban-petrescu/sapim/blob/master/manifest.schema.json). It contains:
 - The name of the API Proxy.
 - The location where the proxy source files are located.
 - A flag indicating that the source files should be treated as a template.
 - A set of placeholder values to be used to "instantiate" the template (only relevant if the above flag is set).
 - A set of key-value maps that will be created when the proxy is deployed.

Example `manifest.yaml`:
```yml
proxy:
  name: my-test-proxy
  path: ./my-test-proxy
  templated: true
  placeholders:
    some-placeholder-name: My string value here
    another-placeholder: Another string value here
maps:
  my-first-map-name:
    some-string-key: Some string value
    some-object-key:
      first-property: Some string
      some-other-property: 1
  my-second-map-name:
    some-key-name: Some value
```

### Templates
Templates consist of regular API proxy source files (XML, JS, PY files) which may have placeholders. The placeholders can be used inside these files with the following notation: `{{placeholder-name}}`.
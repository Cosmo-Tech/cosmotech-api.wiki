A solution is defined in a YAML manifest file in the root of a Cosmo Tech Project.
First you need to be in a valid Cosmo Tech Project created with:
```bash
csm init --sdk-version 8.0 --project myproject
```
In the root path of the projet $PROJECT, you need to create a `Solution.yaml` file.

## OpenAPI Solution Schema Documentation
The `Solution.yaml` structure and properties definition can be found in the [OpenAPI definition of the Solution service](https://github.com/Cosmo-Tech/cosmotech-api/blob/main/solution/src/main/openapi/solutions.yaml#L242)

## Example
```yaml
key: Brewery Solution
name:  Brewery Solution
description: A Brewery Supplier Solution Model which simulate stock, production, transport and customer satisfaction
repository: brewery_solution
version: "1.0.0"
url: https://github.com/Cosm-Tech/brewery.git
tags:
  - Brewery
parameters:
  - id: prefix
    labels:
      fr: Prefix des noms
      en: Names prefix
    varType: string
parameterGroups:
  - id: consumers
    labels:
      fr: Consommateurs
      en: Consumers
    parameters:
      - prefix
run_templates:
  - id: hundred
    name: Full simulation 100 steps
    description: Run a full simulation with 100 steps
    csmSimulation: DeployedSimulation
    tags:
      - Full
      - Supply
    computeSize: highcpu
    parametersHandlerResource:
      storageType: local
      resourcePath: run_templates/hundred/parameters_handler/
    datasetValidatorResource:
      storageType: local
      resourcePath: run_templates/hundred/validator/
    engineResource:
      storageType: local
      resourcePath: run_templates/hundred/engine/
    datasetSchemaResource:
      storageType: local
      resourcePath: run_templates/hundred/schema
    parameterGroups:
      - consumers
```

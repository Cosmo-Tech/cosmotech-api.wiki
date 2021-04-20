A solution is defined in a YAML manifest file in the root of a Cosmo Tech Project.
First you need to be in a valid Cosmo Tech Project created with:
```bash
csm init --sdk-version 8.0 --project myproject
```
In the root path of the projet $PROJECT, you need to create a Solution.yaml file.

Example:
```yaml
id: "1"
key: Brewery Solution
name:  Brewery Solution
description: A Brewery Supplier Solution Model which simulate stock, production, transport and customer satisfaction
repository: brewery_solution
version: "1.0.0"
ownerId: "1"
url: https://github.com/Cosm-Tech/brewery.git
tags:
  - Brewery
run_templates:
  - id: hundred
    name: Full simulation 100 steps
    description: Run a full simulation with 100 steps
    useDirectCsmSimulator: false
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
    EngineResource:
      storageType: local
      resourcePath: run_templates/hundred/engine/
    datasetSchemaResource:
      storageType: local
      resourcePath: run_templates/hundred/schema
    parameterGroups:
      - id: consumers
        labels:
          fr: Consommateurs
          en: Consumers
        parameters:
          - id: prefix
            labels:
              fr: Prefix des noms
              en: Names prefix
            varType: string
```

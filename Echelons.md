# Echelons

Echelons are define in the eechlons-echelons.toml server config file located in the [world save]/serverConfigs folder.

_Figure 1. Default Echelon definition for the Overworld dimension_
```
[Config excerpt goes here]
```
The `[[[echelons]]]` tag defines the top-level element in the list. An echelon has the following properties:
* *dimensions* - a list of fully qualified dimension names that this echelon is applied to, eg. "minecraft:overworld"
# Echelons

Echelons are define in the eechlons-echelons.toml server config file located in the [world save]/serverConfigs folder.

_Figure 1. Default Echelon definition for the Overworld dimension_
```
# list of echelons
[[echelons]]
	dimensions = ["minecraft:overworld"]
	hpFactor = 0.2
	damageFactor = 0.2
	maxDamage = 10.0
	armorFactor = 0.1
	armorToughnessFactor = 1.0
	knockbackIncrement = 0.2
	knockbackResistIncrement = 0.0
	speedFactor = 0.05
	maxSpeed = 0.35
	xpFactor = 0.2
	mobBlacklist = ["minecraft:creeper"]

	[[echelons.stratum]]
		min = 60
		max = 319
		[[echelons.stratum.histogram]]
			level = 0
			weight = 200.0

		[[echelons.stratum.histogram]]
			level = 1
			weight = 100.0
```

The `[[echelons]]` tag defines the top-level element in the list. An echelon has the following properties:
* **dimensions** - a list of fully qualified dimension names that this echelon is applied to, eg. "minecraft:overworld"
* **hpFactor** -
* **maxHp** -
* **damageFactor** -
* **maxDamage** -

> NOTE: all properties do not need to appear in the definition, only the ones that to be modified. eg **maxHp** is not listed and therefor a maximum HP value is not set.`
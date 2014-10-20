0.4.1
-----

Identical to 0.4.0

0.4.0
-----

Breaking changes:

- Removes `CustomTask` class, merging `customHandler` property with related methods into the base task class `GruntTask`.
- `GruntConfig.applyConfig()` no longer merges via `grunt.config.merge`.
- Removes `.addTarget()` and `.hasTarget()` from `MultiTask`.

Other changes:

- Adds handler-based multi task.
- Introduces task config generator as optional constructor argument for `MultiTask`.
- Adds `Module.getModuleNode()`.
- Fixes manifest filtering (`Manifest.filterByModuleNames()`).

0.3.0
-----

Breaking changes:

- Renames classes and methods to better reflect the terminology used throughout Grunt documentation.
    - `Assets.getAssetList()` to `.getAssetNames()`
    - `Asset.assetId` to `.assetName`
    - `PluginTask` to `MultiTask`
    - `GruntConfig.addTask()` to `GruntConfig.addMultiTask()`
    - `GruntConfig.getTask()` to `GruntConfig.addTaskConfig()`
- Switches the roles of `taskName` and `packageName` in `MultiTask`.

Other changes:

- Adds manifest filtering by module names.
- Adds documentation to all classes.

0.2.0
-----

Breaking changes:

- Complete refactoring of `GruntConfig`.
    - Renames `GruntConfig.initConfig()` to `.applyConfig()`.
- Refactors `Manifest`
    - Removes `Manifest.forEachModule()`.
    - Removes `Manifest.getAssetList()`.
- Renames `Assets` to `AssetCollection`, makes it an actual `Collection`.
- Renames `GruntTask.registerTask()` to `.applyTask()`.

Other changes:

- Adds `PluginTask` and `PluginTaskCollection` classes.
- Adds `GruntTaskCollection` class.
- Adds `GruntConfig.addTask()` and `.getTask()`.
- Adds `Module/moduleName`.
- Adds `Manifest.forEachModule()`.
- Adds `Asset.addPrefix()`.

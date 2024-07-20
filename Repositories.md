# EXPERIMENTAL
Warning: this feature is in an experimental state. The data format for defining a new repository is posted here. Until this tag is removed, breaking changes to the data format may occur at any time.

## Requirements
For your extensions to be automatically downloaded by Magian Launcher, please ensure that the directory structure of your repo is appropriate for it.  
**Ensure that addons and plugins are not mixed together in the same parent directory.**

## Data format
An example of a valid repository file is given at [exampleRepo.yaml](https://github.com/ChristopherJTrent/magian_launcherv2/blob/master/exampleRepo.yaml).  
This file's structure is defined below.

* `downloads` (mandatory array)
  * `downloadLink` - A URL that points to a zip file online
  * `filesystemRoot` - (optional) the path inside the zip file to the location of the files that should be copied
    > This can be omitted if the file can be unzipped directly into the `installationRoot`.
  * `installationRoot` - (Optional) the path inside the managed Ashita installation where the zip file's contents should be placed.
    > This can be omitted if the file contents can be placed directly into the root of the managed Ashita installation.  
* `customReplacers` (optional array)
  * `matchPattern` - A string that will be matched at the start of a path
  * `replacement`  - A string that will replace instances of `matchPattern`
* extends (optional string array)
  * each string must match `gh:<username>/<repo name>[@<branch>][/<repo file with ext.>]`
    > <> - required placeholder text  
    > [] - optional placeholder

# HowTo update GeoAPI reference
While [NuGet](http://www.nuget.org) is a fine tool, handling solutions like NetTopologySuite can be quite difficult.
Thus we have come up with some **MSBuild** script to update the GeoAPI refernce.

**So please do not update the GeoAPI nuget packages with the NuGet package manager**

Instead, follow these steps:

1. Install community tasks for MSBuild (https://github.com/loresoft/msbuildtasks/releases)
1. Check for latest GeoAPI package on NuGet (https://www.nuget.org/packages/GeoAPI)
1. Open yourself a developer command shell.
1. Change drive and directory to `<NtsClone>\BuildTools`
1. Run `msbuild GeoApi.targets /t:UpdateGeoAPIVersion /p:geoAPIVersion=<value from step2>`

This should change
- a bunch of `packages.config` files
- `<NtsClone>\BuildTools\GeoAPI.Reference.targets`
- `<NtsClone>\BuildTools\GeoAPI.Pcl.Reference.targets`

Let us know if you have any difficulty to follow this procedure.
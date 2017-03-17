## using msbuild
```
msbuild TeamCity.targets /t:<Target> [/p:<Properties>]
```
where `<Target>` is one of:
* `NuGetPack`:  
Builds for all configured target frameworks and creates a nuget package.
* `BuildRelease20`  
Builds for .Net Framework 2.0
* `BuildRelease35`  
Builds for .Net Framework 3.5 (client profile)
* `BuildRelease40`  
Builds for .Net Framework 4.0 (client profile)
* `BuildRelease403`  
Builds for .Net Framework 4.0.3 (client profile)
* `BuildRelease45`  
Builds for .Net Framework 4.5
* `BuildReleasePCL`  
Builds for .Net Portable Framework 4.5 (Profile 259)
* `BuildReleasePCL40`  
Builds for .Net Portable Framework 4.0 (Profile 328)
* `CallDotNet`  
Builds for .Net Core 1.0 and .Net Core 1.1


Optional properties are
* `AsmVersion`: The assembly version
* `AsmFileVersion`: The assembly file version (defaults to `AsmVersion`)
* `NuGetVersion`: The nuget package version (defaults to `AsmVersion`)
* `GeoApiVersion`: The GeoAPI version

## using xbuild
```
xbuild /p:Configuration=ReleaseLinux NetTopologySuite.sln
```
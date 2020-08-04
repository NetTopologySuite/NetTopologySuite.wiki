1. Merge to `master`.
1. The CI build will automatically publish the appropriate artifacts to NuGet.org.
1. Once NuGet.org finishes processing the details, download the new release's package and symbol package from https://www.nuget.org/packages/NetTopologySuite
1. Create a new release on GitHub for the new version, attaching those two package files you downloaded, detailing what's new in the release.
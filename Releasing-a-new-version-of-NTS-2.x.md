1. Double-check the version numbers in `src/Directory.Build.props`
    1. They're in the `PropertyGroup` labeled "Version numbers"... don't forget `JTSCompatibilityLevel`!
1. Merge to `master`.
    1. I've (@airbreather) been doing it with "`--no-ff`" and "`--no-commit`" so that I can write a special commit message for the release as a whole, but it's not super necessary.  When I do it this way, then I also merge the new commit back to `develop` so that it's never behind `master`.
1. The CI build will automatically publish the appropriate artifacts to NuGet.org.
1. Once NuGet.org finishes processing the details, download the new release's package and symbol package from https://www.nuget.org/packages/NetTopologySuite
1. Create a new release on GitHub for the new version, attaching those two package files you downloaded, detailing what's new in the release.
1. Regenerate the doc site
    1. On Windows: run `generate-and-push-docs.cmd` from the root **while on the `master` branch**.
    1. On Linux: still haven't gotten around to writing a proper script for it... just follow that manually for now.

Then, prepare for development of the next version:
1. Merge anything back to `develop` that was added to `master` for the release.
1. Bump up the version numbers in `src/Directory.Build.props`.
1. Update the `ApiCompat` version numbers in `src/NetTopologySuite/NetTopologySuite.csproj` so that builds will fail if we break any of the new APIs added in this new version.
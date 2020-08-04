1. Merge to `master`.
    1. I've (@airbreather) been doing it with "`--no-ff`" and "`--no-commit`" so that I can write a special commit message for the release as a whole, but it's not super necessary.  When I do it this way, then I also merge the new commit back to `develop` so that it's never behind `master`.
1. The CI build will automatically publish the appropriate artifacts to NuGet.org.
1. Once NuGet.org finishes processing the details, download the new release's package and symbol package from https://www.nuget.org/packages/NetTopologySuite
1. Create a new release on GitHub for the new version, attaching those two package files you downloaded, detailing what's new in the release.
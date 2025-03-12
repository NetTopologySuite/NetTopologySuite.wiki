1. Double-check the version numbers in `src/Directory.Build.props`
   1. They're in the `PropertyGroup` labeled "Version numbers"... don't forget `JTSCompatibilityLevel`!
1. Check all the `PackageReference`s to make sure that everything still makes sense. Not everything needs to be updated to the very latest every time, but there ought to be a reason for anything that is held back.
   1. An example of a reason to hold something back: when updating to 2.6.0, I (@airbreather) couldn't "just" push NUnit to 4.x due to breaking changes, but I **could** push it to the latest 3.x version.
   1. An example of why it's still important to check: we were [early](https://github.com/NetTopologySuite/NetTopologySuite/commit/48b2b69ecf448c89f2bc2ce3f43f4aa995ba1e07) adopters of the `Microsoft.SourceLink.GitHub` package. In the time since we added this, the .NET SDK moved on and started to include it in-the-box... meaning that our `PackageReference` was actually causing us to use an **older** version than what would happen if we had omitted it entirely.
1. Merge to `main`.
   1. I've (@airbreather) been doing it with "`--no-ff`" and "`--no-commit`" so that I can write a special commit message for the release as a whole, but it's not super necessary.  When I do it this way, then I also merge the new commit back to `develop` so that it's never behind `main`.
1. The CI build will automatically publish the appropriate artifacts to NuGet.org.
1. Once NuGet.org finishes processing the details, download the new release's package and symbol package from https://www.nuget.org/packages/NetTopologySuite
1. Create a new release on GitHub for the new version, attaching those two package files you downloaded, detailing what's new in the release.
1. Regenerate the doc site
   1. On Windows: run `generate-and-push-docs.cmd` from the root **while on the `main` branch**.
   1. On Linux: still haven't gotten around to writing a proper script for it... just follow that manually for now.
   1. (TODO: flesh this out) the [docfx global tool](https://www.nuget.org/packages/docfx), which is the current version of this thing, actually works perfectly well on Linux.

Then, prepare for development of the next version:
1. Merge anything back to `develop` that was added to `main` for the release.
1. Bump up the version numbers in `src/Directory.Build.props`.
1. Update the `ApiCompat` version numbers in `src/NetTopologySuite/NetTopologySuite.csproj` so that builds will fail if we break any of the new APIs added in this new version.
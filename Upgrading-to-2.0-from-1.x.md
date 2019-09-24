In order to provide a cleaner, simpler experience for users and to better match the functionality of JTS, 2.0 includes many breaking changes that will affect users upgrading from 1.x.

# Target frameworks
Throughout the years, NetTopologySuite 1.x targeted many platforms, and until (relatively) late in the 1.x series, it even supported the long obsolete .NET Framework 2.0.  The last 1.x release still even supported .NET Framework 3.5.

In addition, NetTopologySuite 1.x used multi-targeting to allow it to run on all platforms that implement any version of the .NET Standard, with separate targets for each higher .NET Standard version that offered something useful (e.g., operations in NetTopologySuite that require file I/O are missing from the .NET Standard 1.0 target because file I/O is only available in .NET Standard 1.3 or higher; because of this, we chose to also build a version that targets .NET Standard 1.3, which enables [this and certain other things that we use](https://github.com/NetTopologySuite/NetTopologySuite/blob/404a70804f78050eab7033ec823f7bdd2a3183ed/NetTopologySuite.Common.props#L70-L73)).

All of this caused a (minor) drain on development efforts, and we were still effectively limited to using only the lowest-common-denominator of tools available to us (in essence, .NET Framework 3.5 only, unless there was a compelling benefit to use something that was added in later releases).

Starting with NetTopologySuite 2.0, .NET Standard 2.0 is now the new "least common denominator" that will be supported throughout the entire 2.x series.  See [this table](https://docs.microsoft.com/en-us/dotnet/standard/net-standard#net-implementation-support) for an up-to-date list of platforms that support .NET Standard 2.0; reproduced here, as of 2019-09-24:
1. .NET Framework 4.6.1 thru .NET Framework 4.7.1 (with varying degrees of stress)
1. .NET Framework 4.7.2+ (mostly smoothly)
1. .NET Core 2.0 or higher
1. Mono 5.4 or higher
1. Xamarin.iOS 10.14 or higher
1. Xamarin.Mac 3.8 or higher
1. Xamarin.Android 8.0 or higher
1. Universal Windows Platform 10.0.16299 or higher
1. Unity 2018.1 or higher

# GeoAPI is gone
1.x referenced a package called "`GeoAPI.Core`".  This often caused friction during NetTopologySuite development and made it possible to run into method binding errors when package versions were out-of-date with respect to one another.

As of 2.0, all relevant types from "`GeoAPI.Core`" have been either moved into NetTopologySuite or (see later) deleted outright.

# Package naming
(Relatively) late in the 1.x series, the NetTopologySuite packages were split in order to enable most of the software to be relicensed under the more permissive BSD 3-clause license.  "`NetTopologySuite`" turned into a metapackage that referenced "`NetTopologySuite.Core`" (BSD 3-clause) and "`NetTopologySuite.CoordinateSystems`" (LGPL 2.1+).

As of 2.0, "`NetTopologySuite.Core`" was renamed to "`NetTopologySuite`".  "`NetTopologySuite.CoordinateSystems`" has no equivalent as of the 2.0 release.

## NetTopologySuite.CoordinateSystems
`ProjNet4GeoAPI` (now `ProjNet`) also had several breaking changes in its own 2.0, and with the removal of GeoAPI packages, there is no longer a convenient common "thing" for a 2.0 equivalent of `NetTopologySuite.CoordinateSystems` to reference in order to do what it does.

That package had just one class with just one helper method that can actually be rewritten short enough to put here:
```csharp
public static Geometry Transform(this Geometry geometry, MathTransform mathTransform)
{
    geometry = geometry.Copy();
    geometry.Apply(new MathTransformFilter(mathTransform));
    return geometry;
}

private sealed class MathTransformFilter : ICoordinateSequenceFilter
{
    private readonly MathTransform _mathTransform;

    public MathTransformFilter(MathTransform mathTransform)
        => _mathTransform = mathTransform;

    public bool Done => false;
    public bool GeometryChanged => true;

    public void Filter(CoordinateSequence seq, int i)
    {
        var (x, y, z) = _mathTransform.Transform(seq.GetX(i), seq.GetY(i), seq.GetZ(i));
        seq.SetX(i, x);
        seq.SetY(i, y);
        seq.SetZ(i, z);
    }
}
```

# Interfaces
1.x had many interfaces (many of which were defined in "`GeoAPI.Core`") that were, effectively, just duplicates of classes.  On the surface, these appear to enable programming against a model that does not depend on any particular implementation, which we all know is a "good thing".

In reality, there were few-to-no alternative implementations of these interfaces, and every "alternative" implementation would either be required to fully implement a huge stack of members that all need to be consistent with one another (a daunting task), or just implement the ones that they directly need, leaving many "unimplemented" by having them throw an exception at runtime.

These interfaces also had a cost to the development team: because not all .NET Standard 2.0 platforms support C# 8 default interface implementations, every addition to an interface is potentially a breaking change.  Furthermore, because JTS did not use its own interfaces for many of the things we did, there were some cases where NetTopologySuite would cast to one of its classes anyway in order to continue its work.

In 2.0, many of these interfaces were removed, in favor of their corresponding classes.  This table attempts to list the most important ones (as of 2019-09-24, it's a work in progress):

| 1.x Interface | 2.0 Class | Notes |
|-|-|-|
|IGeometryServices|NtsGeometryServices||
|IGeometryFactory|GeometryFactory||
|IPrecisionModel|PrecisionModel||
|IGeometry|Geometry||
|IPoint|Point||
|ICurve|LineString||
|ILineString|LineString||
|ILinearRing|LinearRing||
|ISurface|Polygon||
|IPolygon|Polygon||
|IGeometryCollection|GeometryCollection||
|IMultiPoint|MultiPoint||
|IMultiCurve|MultiCurve||
|IMultiLineString|MultiLineString||
|IMultiSurface|MultiPolygon||
|IMultiPolygon|MultiPolygon||
|ICoordinateBuffer|N/A|1|
|IBufferParameters|BufferParameters||
|IGeometryIOSettings|N/A|2|
|IGeometryReader<TSource>|N/A|2|
|IBinaryGeometryReader|N/A|2|
|IGeometryWriter<TSink>|N/A|2|
|IBinaryGeometryWriter|N/A|2|
|ITextGeometryWriter|N/A|2|
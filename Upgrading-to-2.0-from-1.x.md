In order to provide a cleaner, simpler experience for users and to better match the functionality of JTS, 2.0 includes many breaking changes that will affect users upgrading from 1.x.

# GeoAPI is gone
1.x referenced a package called "`GeoAPI.Core`".  This often caused friction during NetTopologySuite development and made it possible to run into method binding errors when package versions were out-of-date with respect to one another.

As of 2.0, all relevant types from "`GeoAPI.Core`" have been either moved into NetTopologySuite or (see later) deleted outright.

# Package naming
(Relatively) late in the 1.x development cycle, the NetTopologySuite packages were split in order to enable most of the software to be relicensed under the more permissive BSD 3-clause license.  "`NetTopologySuite`" turned into a metapackage that referenced "`NetTopologySuite.Core`" (BSD 3-clause) and "`NetTopologySuite.CoordinateSystems`" (LGPL 2.1+).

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
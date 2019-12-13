# Modifying all the coordinates in a `Geometry`

```csharp
static void Modify(Geometry g)
{
    g.Apply(new CustomFilter());
}

class CustomFilter : ICoordinateSequenceFilter
{
    bool ICoordinateSequenceFilter.Done => false;
    bool ICoordinateSequenceFilter.GeometryChanged => true;

    public void Filter(CoordinateSequence seq, int i)
    {
        // make your changes to the coordinate in seq at index i
    }
}
```
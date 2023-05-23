
NetTopologySuite implements the [_Visitor pattern_](https://en.wikipedia.org/wiki/Visitor_pattern). This is done with a set of interfaces which each define a `Filter` method that takes a specific object of a geometry's graph as argument. The `Geometry` classes have `Apply` methods defined which take these interfaces as argument and invoke the `Filter` method for each such item. Using this technique you can implement additional functionality without having to change the existing classes. 

# The filter interfaces
The following interfaces are defined:

* [`ICoordinateFilter`](/NetTopologySuite/NetTopologySuite/blob/main/src/NetTopologySuite/Geometries/ICoordinateFilter.cs)   
  Classes implementing this filter must implement a `void Filter(Coordinate)` method. It is called __once for each `Coordinate`__ that defines the geometry. There is no way to abort this iteration.   
  Even though you could modify these coordinates within the `Filter` method there is no guarantee that these modifications actually change the geometry in any way. Geometries can store coordinate data in a different form.

* [`ICoordinateSequenceFilter`](/NetTopologySuite/NetTopologySuite/blob/main/src/NetTopologySuite/Geometries/ICoordinateSequenceFilter.cs)   
  Classes implementing this filter must implement a 
  * `void Filter(CoordinateSequence, int)` method and the two properties 
  * `bool Done { get; }` and 
  * `bool GeometryChanged { get; }`.   
 
  Like with `ICoordinateFilter` the `Filter` method is called __once for each coordinate entry in the `CoordinateSequence`s__ that define the geometry, but here you are able to abort the processing of this filter by setting `Done`.   
  By implementing this interface you are able to change the geometry's coordinate data. If you do so, you __must__ set the `GeometryChanged` property to indicate that cached values like `Geometry.EnvelopeInternal` are invalidated.

* [`IEntireCoordinateSequenceFilter`](/NetTopologySuite/NetTopologySuite/blob/main/src/NetTopologySuite/Geometries/IEntireCoordinateSequenceFilter.cs)   
  Classes implementing this filter must implement a 
  * `void Filter(CoordinateSequence)` method and the two properties 
  * `bool Done { get; }` and 
  * `bool GeometryChanged { get; }`.   

  The difference to `ICoordinateSequenceFilter` is that the `Filter` method is only called __once for each `CoordinateSequence`__ defining the geometry. This should be sufficient for most use-cases and offers a significant performance benefit compared to `ICoordinateSequenceFilter`.
 
* [`IGeometryComponentFilter`](/NetTopologySuite/NetTopologySuite/blob/main/src/NetTopologySuite/Geometries/IGeometryComponentFilter.cs)   
  Classes implementing this filter must implement a `void Filter(Geometry)` method. The filter method is called for every geometry component that is not made up of other geometry components. The geometry types that need to be handled thus are limited to `Point`, `LineString` and `LinearRing`.

* [`IGeometryFilter`](/NetTopologySuite/NetTopologySuite/blob/main/src/NetTopologySuite/Geometries/IGeometryFilter.cs)    
  Classes implementing this filter must implement a `void Filter(Geometry)` method. The filter method is called for the geometry and every geometry component.

# Example usages
## In-place Coordinate transformation with `IEntireCoordinateSequenceFilter`
The following class is an implementation if the `IEntireCoordinateSequenceFilter` that can be used to perform in-place coordinate transformation. In order to use it you will need to add a reference to the [ProjNet package](https://www.nuget.org/packages/ProjNet) to your project.
```C#
/// <summary>
/// The signature for a method to get ordinate values out of a <c>CoordinateSequence</c>
/// </summary>
/// <param name="sequence">The coordinate sequence</param>
/// <param name="xy">The array of x- and y-ordinate values</param>
/// <param name="z">The array of z-ordinate values</param>
public delegate void GetOrdinatesFn(NetTopologySuite.Geometries.CoordinateSequence sequence, out ProjNet.Geometries.XY[] xy, out double[]? z);

/// <summary>
/// The signature for a method to set the transformed ordinate values to a <c>CoordinateSequence</c>
/// </summary>
/// <param name="xy">The array of x- and y-ordinate values</param>
/// <param name="z">The array of z-ordinate values</param>
/// <param name="sequence">The coordinate sequence</param>
public delegate void SetOrdinatesFn(ProjNet.Geometries.XY[] xy, double[]? z, NetTopologySuite.Geometries.CoordinateSequence sequence);


/// <summary>
/// This filter class applies a <see cref="ProjNet.CoordinateSystems.Transformations.MathTransform"/> 
/// to a <see cref="NetTopologySuite.Geometries.Geometry"/>.
/// </summary>
public class TransformationFilter : NetTopologySuite.Geometries.IEntireCoordinateSequenceFilter
{
    private readonly ProjNet.CoordinateSystems.Transformations.MathTransform _mt;
    private readonly GetOrdinatesFn _getOrdinates;
    private readonly SetOrdinatesFn _setOrdinates;

    /// <summary>
    /// Creates an instance of this class using the <see cref="ProjNet.CoordinateSystems.Transformations.ICoordinateTransformation.MathTransform"/>
    /// </summary>
    /// <param name="ct">A coordinate transformation</param>
    public TransformationFilter(ProjNet.CoordinateSystems.Transformations.ICoordinateTransformation ct) 
        : this(ct?.MathTransform)
    { }

    /// <summary>
    /// Creates an instance of this class using the <see cref="ProjNet.CoordinateSystems.Transformations.ICoordinateTransformation.MathTransform"/>
    /// </summary>
    /// <param name="ct">A coordinate transformation</param>
    /// <param name="getOrdinates">A delegate to the function that extracts ordinate values from a <c>CoordinateSequence</c></param>
    /// <param name="setOrdinates">A delegate to the function that sets transformed ordinate values to a <c>CoordinateSequence</c></param>
    public TransformationFilter(ProjNet.CoordinateSystems.Transformations.ICoordinateTransformation ct,
        GetOrdinatesFn getOrdinates, SetOrdinatesFn setOrdinates)
        : this(ct?.MathTransform, getOrdinates, setOrdinates)
    { }

    /// <summary>
    /// Creates an instance of this class using the provided <see cref="ProjNet.CoordinateSystems.Transformations.MathTransform"/>
    /// </summary>
    /// <param name="mt">A math transform object</param>
    public TransformationFilter(ProjNet.CoordinateSystems.Transformations.MathTransform? mt) 
        : this(mt, DefaultGetOrdinates, DefaultSetOrdinates)
    { }

    /// <summary>
    /// Creates an instance of this class using the <see cref="ProjNet.CoordinateSystems.Transformations.CoordinateTransformation.MathTransform"/>
    /// </summary>
    /// <param name="mt">A math transform object</param>
    /// <param name="getOrdinates">A delegate to the function that extracts ordinate values from a <c>CoordinateSequence</c></param>
    /// <param name="setOrdinates">A delegate to the function that sets transformed ordinate values to a <c>CoordinateSequence</c></param>
    public TransformationFilter(ProjNet.CoordinateSystems.Transformations.MathTransform? mt,
        GetOrdinatesFn getOrdinates, SetOrdinatesFn setOrdinates)
    {
        // Assign the math transform
        _mt = mt ?? new ProjNet.CoordinateSystems.Transformations.AffineTransform(1, 0, 0, 0, 1, 0);

        // Every coordinate sequence needs to be handled
        Done = false;

        // We assume that we don't have an identity transform.
        GeometryChanged = true;

        // Set ordinate getter and setter functions
        _getOrdinates = getOrdinates ?? DefaultGetOrdinates;
        _setOrdinates = setOrdinates ?? DefaultSetOrdinates;
    }

    public void Filter(NetTopologySuite.Geometries.CoordinateSequence sequence)
    {
        if (sequence == null || sequence.Count == 0)
            return;

        // Get ordinates for transformation
        _getOrdinates(sequence, out ProjNet.Geometries.XY[] xy, out double[]? z);

        // Create Spans
        var sxy = new Span<ProjNet.Geometries.XY>(xy, 0, sequence.Count);
        var sz = z == null ? default : new Span<double>(z, 0, sequence.Count);

        // Perform transformation
        _mt.Transform(sxy, sz);

        // Set ordinates
        _setOrdinates(xy, z, sequence);
    }

    /// <summary>
    /// Gets a value indicating if the visiting process can be exited.
    /// </summary>
    public bool Done { get; }

    /// <summary>
    /// Gets a value indicating that ordinate values of the geometry have been altered.
    /// </summary>
    public bool GeometryChanged { get; private set; } = false;

    /// <summary>
    /// A default implementation to get ordinate values out of a <c>CoordinateSequence</c>
    /// <para/>
    /// This is a naive implementation, there is room for improvement depending on the <c>CoordinateSequence</c> class used.
    /// </summary>
    /// <param name="sequence">The coordinate sequence</param>
    /// <param name="xy">The array of x- and y-ordinate values</param>
    /// <param name="z">The array of z-ordinate values</param>
    private static void DefaultGetOrdinates(NetTopologySuite.Geometries.CoordinateSequence sequence, out ProjNet.Geometries.XY[] xy, out double[]? z)
    {
        xy = System.Buffers.ArrayPool<ProjNet.Geometries.XY>.Shared.Rent(sequence.Count);
        for(int i = 0; i < sequence.Count; i++) {
            xy[i].X = sequence.GetX(i);
            xy[i].Y = sequence.GetY(i);
        }

        if (sequence.HasZ)
        {
            z = System.Buffers.ArrayPool<double>.Shared.Rent(sequence.Count);
            for (int i = 0; i < sequence.Count; i++)
                z[i] = sequence.GetZ(i);
        }
        else 
        { 
            z = null; 
        }
    }

    /// <summary>
    /// A default implementation to set the transformed ordinate values to a <c>CoordinateSequence</c>
    /// <para/>
    /// This is a naive implementation, there is room for improvement depending on the <c>CoordinateSequence</c> class used.
    /// This step might not be needed at all.
    /// </summary>
    /// <param name="xy">The array of x- and y-ordinate values</param>
    /// <param name="z">The array of z-ordinate values</param>
    /// <param name="sequence">The coordinate sequence</param>
    private static void DefaultSetOrdinates(ProjNet.Geometries.XY[] xy, double[]? z, NetTopologySuite.Geometries.CoordinateSequence sequence)
    {
        for (int i = 0; i < sequence.Count; i++)
        {
            sequence.SetX(i, xy[i].X);
            sequence.SetY(i, xy[i].Y);
        }
        System.Buffers.ArrayPool<ProjNet.Geometries.XY>.Shared.Return(xy);

        if (sequence.HasZ && z != null)
        {
            for (int i = 0; i < sequence.Count; i++)
                sequence.SetZ(i, z[i]);
            System.Buffers.ArrayPool<double>.Shared.Return(z);
        }
    }
}
```
To invoke this filter class you need to 
1. create two `CoordinateSystem`s defined in the ProjNet library and use them to 
2. create a `CoordinateTransformation` (using a `CoordinateTransformationFactory`). Use that transformation object and 
3. create a `TransformationFilter` and apply it on a `Geometry`

Here is an example:
```C#
// Create the spatial reference systems (CoordinateSystem)
var epsg4326 = ProjNet.CoordinateSystems.GeographicCoordinateSystem.WGS84;
var epsg3857 = ProjNet.CoordinateSystems.ProjectedCoordinateSystem.WebMercator;

// Create a coordinate transformation using CoordinateTransformationFactory
var ct = new ProjNet.CoordinateSystems.Transformations.CoordinateTransformationFactory().CreateFromCoordinateSystems(epsg4326, epsg3857);

// Create the transformation filter
var tf = new TransformationFilter(ct);

// Get Geometry from somewhere
var reader = new NetTopologySuite.IO.WKTReader();
var geom = reader.Read(
    @"POLYGON ((7.48215 53.47059, 7.48211 53.47019, 7.48209 53.47, 7.48206 53.46962, 7.48204 53.46929,
7.48242 53.4693, 7.48258 53.4693, 7.48272 53.46931, 7.48274 53.46976, 7.48274 53.46983,
7.48276 53.47006, 7.48277 53.47021, 7.48277 53.47022, 7.48277 53.47048, 7.48263 53.47051,
7.48215 53.47059),
(7.48253 53.46935, 7.48258 53.46938, 7.48263 53.46935, 7.48258 53.46932, 7.48253 53.46935),
(7.48257 53.4698, 7.48262 53.46987, 7.48267 53.46987, 7.48267 53.46979, 7.48257 53.4698),
(7.48259 53.47027, 7.48256 53.46993, 7.48234 53.46994, 7.48227 53.46994, 7.48227 53.46997,
7.48231 53.47028, 7.48259 53.47027))");

// Apply the transformation filter
geom.Apply(tf);

// The coordinates of geom are now in the WebMercator
```
## Maui graphics rendering with `IGeometryFilter`
```C#
using Microsoft.Maui.Graphics;
using NetTopologySuite.Geometries;
using NetTopologySuite.Geometries.Utilities;

using Point = NetTopologySuite.Geometries.Point;

namespace MauiRenderer;
public class MauiRenderer : IGeometryFilter
{
    /// <summary>
    /// Creates an instance of this class for the given <paramref name="canvas"/>
    /// </summary>
    public MauiRenderer(ICanvas canvas, Envelope envelope, RectF canvasSize, RectF invalidRect)
    {
        Canvas = canvas;

        double sx = canvasSize.Width / envelope.Width;
        double sy = canvasSize.Height / envelope.Height;
        double s = Math.Min(sx, sy);
        double sex = sx / s;
        double sey = sy / s;

        var atTranslate = AffineTransformation.TranslationInstance(
            -(envelope.Centre.X - 0.5 * envelope.Width * sex),
            -(envelope.Centre.Y + 0.5 * envelope.Height * sey));
        var atScale = AffineTransformation.ScaleInstance(s, -s);

        Matrix = atTranslate.Compose(atScale);
    }

    private ICanvas Canvas { get; }

    private AffineTransformation Matrix { get; }

    public PointF ToMauiPoint(CoordinateSequence seq, int idx) {
        var dst = new Coordinate();
        Matrix.Transform(seq.GetCoordinate(idx), dst);
        return new PointF((float)dst.X, (float)dst.Y);
    }

    public void Filter(Geometry geom)
    {
        // Check if there is anything to render
        if (geom == null || geom.IsEmpty)
            return;

        // For points invoke renderer
        if (geom is Point pt)
        {
            Render(pt);
            return;
        }
        // For lines invoke renderer
        if (geom is LineString ls)
        {
            Render(ls);
            return;
        }
        // For polygons invoke renderer
        if (geom is Polygon pg)
        {
            Render(pg);
            return;
        }

        // Iterate over geometry items
        for (int i = 0; i < geom.NumGeometries; i++)
            Filter(geom.GetGeometryN(i));
    }

    private void Render(Point pt)
    {
        var mpt = ToMauiPoint(pt.CoordinateSequence, 0);

        Canvas.FillCircle(mpt, 3);
        Canvas.DrawCircle(mpt, 3);
    }

    private void Render(LineString ln)
    {

        var seq = ln.CoordinateSequence;
        if (seq.Count == 0) return;

        var linePath = new PathF(ToMauiPoint(seq, 0));
        for (int i = 1; i < seq.Count; i++)
        {
            linePath.LineTo(ToMauiPoint(seq, i));
        }

        Canvas.DrawPath(linePath);
    }

    private void Render(Polygon pg)
    {
        if (pg.IsEmpty) return;

        var pgPath = new PathF();
        RenderRing((LinearRing)pg.ExteriorRing, pgPath);
        for (int i = 0; i < pg.NumInteriorRings; i++)
            RenderRing((LinearRing)pg.GetInteriorRingN(i), pgPath);

        // Note: You have to have a fill brush assigned to the Canvas
        Canvas.FillPath(pgPath);
        Canvas.DrawPath(pgPath);
    }

    private void RenderRing(LinearRing rg, PathF path)
    {
        var seq = rg.CoordinateSequence;
        if (seq.Count == 0) return;

        path.MoveTo(ToMauiPoint(seq, 0));
        for (int i = 1; i < seq.Count - 1; i++)
        {
            path.LineTo(ToMauiPoint(seq, i));
        }
        path.Close();
    }
}
```
To use this `IGeometryFilter` implementation you need to create a `IDrawable` like
```C#
using NetTopologySuite.Features;
using NetTopologySuite.Geometries;

namespace MauiRendererSample.Drawables;

internal class FeaturesDrawable : IDrawable
{
    public IList<IFeature> Features { get; set; }

    private Envelope Envelope { 
        get
        {
            var env = new Envelope();
            var fc = Features;
            for (int i = 0; i < fc.Count; i++)
                env.ExpandToInclude(fc[i].Geometry.EnvelopeInternal);
            return env;
        }
    }

    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        var fc = Features;
        var env = Envelope;
        var mr = new MauiRenderer.MauiRenderer(canvas, env, dirtyRect, dirtyRect);

        canvas.SaveState();
        canvas.StrokeColor = Colors.Aqua;
        canvas.StrokeSize = 1;
        canvas.FillColor = Colors.Aquamarine;

        for (int i = 0; i < fc.Count; i++) 
        {
            mr.Filter(fc[i].Geometry);
        }

        canvas.RestoreState();
    }
}
```
and use that as a resource for a `GraphicsView` control.
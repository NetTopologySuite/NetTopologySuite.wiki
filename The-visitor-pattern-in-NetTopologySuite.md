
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
* In-place Coordinate transformation with `IEntireCoordinateSequenceFactory`
* Maui graphics rendering with `IGeometryComponentFilter`

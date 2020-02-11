## Binding custom defined classes and enumeration in Play framework

1. **Using Custom Types in Queries with Slick**:
If you need a custom column type you can implement ColumnType. The most common scenario is mapping an application-specific type to an already supported type in the database. This can be done much simpler by using MappedColumnType which takes care of all the boilerplate. If you are using the custom type with the filter in Slick ( === operator) then you need to implement type mapper in scope. [Slick Documentation](http://scala-slick.org/doc/3.0.0/userdefined.html#using-custom-scalar-types-in-queries)

```  // And a ColumnType that maps it to Int
  implicit val SupplierIDColumnType = MappedColumnType.base[SupplierID, Int](
     s => s.id,    // map SupplierID to Int
     i => SupplierID(i) // map Int to SupplierID
  )
```

2. **Custom Routing**
Play provides a mechanism to bind types from path or query string parameters. You can provide an implementation of `PathBindable[A]` for any type `A` you want to be able to bind directly from the request path. [Play Custom Routing](https://www.playframework.com/documentation/2.8.x/ScalaRequestBinders#Custom-Routing)

3. **Bind the custom types field to request body**

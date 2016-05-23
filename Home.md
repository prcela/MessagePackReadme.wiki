## Un/packing complex hierarchy with [a2/MessagePack.swift](https://github.com/a2/MessagePack.swift)

For this concept let use a simple structure that is contained as array in parent structure. 

    struct Point {
       var id: Int64
       var x: Double
       var y: double
    }

    struct Triangle {
      let id: Int64
      let points: [Point]
    }

Define the **packing** behavior with following protocol:

    protocol Packable
    {
      init(value:MessagePackValue)
      func messagePackValue() -> MessagePackValue
    }

Init function creates a struct from packed value, while the messagePackValue() packs the struct into packed value.

Extend the Point struct with Packable protocol:

    struct Point: Packable {
      ...
      init(value: MessagePackValue)
      {
        var gen = value.arrayValue!.generate()
        
        id = gen.next()!.integerValue!
        x = gen.next()!.doubleValue!
        y = gen.next()!.doubleValue!
      }
    
      func messagePackValue() -> MessagePackValue
      {
        let value: MessagePackValue = [
            MessagePackValue(id),
            MessagePackValue(x),
            MessagePackValue(y)
        ]
        return value
      }
  }

Extend the Triangle struct with Packable protocol:

    struct Triangle: Packable {
      let id: Int64
      let points: [Point]

      init(value: MessagePackValue)
      {
        var gen = value.arrayValue!.generate()
        
        id = gen.next()!.integerValue!
        points = gen.next()!.arrayValue!.map { (value) -> Point in
          return Point(value: value)
          }      
      }
    
      func messagePackValue() -> MessagePackValue
      {
        let value: MessagePackValue = [
            MessagePackValue(id),
            MessagePackValue(points.map { (p) -> MessagePackValue in 
              return p.messagePackValue()
            })
        ]
        return value
      }
      
    }
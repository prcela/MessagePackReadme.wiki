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

Init function unpacks the native struct from a packed value, while the messagePackValue() packs the struct into packed value.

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

Now lets pack some triangle:

        let packed = pack(triangle.messagePackValue())
        let data = packed.withUnsafeBufferPointer({ buffer in
            return NSData(bytes: buffer.baseAddress, length: buffer.count)
        })
        
        do {
            try data.writeToURL(someURL, options: [.DataWritingAtomic])
        } ...

Let unpack some data to final structs:

    if let data = NSData(contentsOfURL: cachedURL)
    {
      do {
        let bytes = data.bytes()
        let value = try unpack(bytes)
        let triangle = Triangle(value: value)
        // ... do whatever with triangle
      } catch let e as NSError {
     }

For the code purity, the bytes converting function is isolated as the NSData extension:

    extension NSData
    {
      func bytes() -> [Byte]
      {
        let count = length / sizeof(Byte)
        
        // create array of appropriate length:
        var byteData = [Byte](count: count, repeatedValue: 0)
        
        // copy bytes into byte array
        getBytes(&byteData, length:count * sizeof(Byte))
        
        return byteData
      }
    }
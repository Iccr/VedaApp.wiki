#### create model directly form url or from file containing your json. 

#### BONUS: You can specify if you are going to use __REALM__ for offline database or not.

#### make sure you have:

in your pod file. 
and ```pod install``` is success

### create model from url:

you have to generate a config file. where you can add url and other header setting.

```veda generate model config```

this will create a ```config.json``` file in the current directory. which contains default json placeholders.

```json
{
  "url": "url",
  "headers": {
      "Authorization": "token",
      "OtherHeaders": "add as your need"
  }
}
```

you can add your own url and headers in this. At the moment only get request are supported. 


#### create the actual model:

on the same directory of config.json, just enter

```veda generate model```

veda-apps will read your config.json file  and fetch the json response from the url and parse it for you. all the files are automatically generated in the same directory.

 **Example of generate file**
```swift
import ObjectMapper
import RealmSwift

class Store: Mappable {
    var links: Links?
    var data: Data?

    init?(map: Map) {
            self.init()
    }

    func mapping(map: Map) {
            links <- map["links"]
            data <- map["data"]

    }
}
```

#### or you can pass the path for the file containing your json response.

```veda generate model -f path_to_your_json_file```

in case if the json file is in same directory. simple pass its name

```veda generate mode -f input.json```

### Realm support

you can use **--r** or **--realm** switch to get the realm support. 

```veda generate model --realm```

this will generate the model ready to use for realm.

#### Example

```swift
import ObjectMapper
import RealmSwift

class Data: Object, Mappable {
    @objc dynamic var type: String = ""
    @objc dynamic var id: String = ""
    @objc dynamic var ints: [Int] = []
    @objc dynamic var persons = List<Person>()
    @objc dynamic var attributes: Attributes?
    @objc dynamic var link: Link?
    @objc dynamic var relationship: Relationship?

    required convenience init?(map: Map) {
            self.init()
    }

    override class func primaryKey() -> String? {
            // change according to your requirement
            return "id"
    }

    func mapping(map: Map) {
            type <- map["type"]
            id <- map["id"]
            attributes <- map["attributes"]
            links <- map["links"]
            relationships <- map["relationships"]

    }
}
```

### Moya-ModelMapper Support
you can use **-m** switch to get the moya model mapper support. 

```veda generate model -m path_to_json_file```

this will generate the model ready to use with Moya Model-mapper.

#### Example
```swift
import Moya
import Mapper

struct Category: Mappable {
    let id: String
    let name: String
    let isActive: Int
    
    init(map: Mapper) throws {
        id = try map.from(Key.id)
        name = try map.from(Key.name)
        isActive = try map.from(Key.isActive)
        
    }
    
    struct Key {
        static let id = "_id"
        static let name = "name"
        static let isActive = "is_active"
        
    }
}
```

all types and the default values are automatically handled. Even Arrays, either Array of custom class or primitive types are handled by veda apps. 
To create a node, define its properties and labels. then call **Connection.CreateNode()**
```Csharp
var properties = new Dictionary<string, string>();
var labels = new HashSet<string>();
properties.Add("Name", "Alice");
labels. Add("Person");

var nodeOne = Connection.CreateNode(properties, labels);
```
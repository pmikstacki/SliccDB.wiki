In this case we update a relation, but we can also update nodes this way. 
```Csharp
//We query the relation that we need. It has a name Likes and property How Much
var relation = Connection.Relations("Likes").ToList().FirstOrDefault();
            relation.Properties["How Much"] = "Not So Much";
            relation.Labels.Add("Love Hate Relationship");

Connection.Update(relation);
```
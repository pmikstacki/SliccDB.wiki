To create a relation we need to query both nodes that we want to connect. We can use the
```Csharp
Connection.CreateRelation(
"Likes", 
sn => Connection.Nodes().Properties("Name".Value("Steve")).Labels("Person").FirstOrDefault()
,tn => Connection.Nodes().Properties("Name".Value("Alice")).Labels("Person").FirstOrDefault()
,properties, labels);
```
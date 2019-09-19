Welcome to the Angular wiki!

# MongoDB 

MongoDB stores the DB in the document format. Document is a JSON string string

Example: 


## MongoDB Commands
* show data bases 
`show`

* Create User
```
db.createUser(
{
  user: "vykuntarao",
  pwd: "1234" , 
  roles: [
    "readwrite", "dbAdmin"     
  ]
 }
```

* Create a Collection
```
db.createCollection("customers")
```

* List Collection
```
show collections
```

* Insert data to collection
```
db.customer.insert({first_name:"VykuntaRao" , last_name = "nadakuditi"}) ;
```
To Insert the multiple objects in to the collections pass the Array of JSON Objects

NoSql DBs update the Schema at runtime. 

* Select/View collections
```
db.customers.find() ; 

//Format the Document
db.customers.pretty() ; 
```
* Update the Document

```
db.customers.update({first_name = "vykuntarao" } , {first_name = "vykuntarao" , last_name"nadakuditi" , gender= "male" } )
//Set a value
db.customer.update({first_name="vykuntarao"} , {$set:{gender= "male"}} ) 
//Increment
db.customer.update({first_name="vykuntarao"} , {$inc:{age= 5}} ) 
//Remove a value
db.customer.update({first_name="vykuntarao"} , {$unset:age} ) 
//upsert - Insert if not available 
db.customer.update({first_name="Mary"} , {first_name= "Mary" , last_name="Smith"} {upsert: true}) ; 

db.customers.update({fisrt_name="Mary"} , {$rename: {"gender"="sex"}} ) ; 
```

* Remove Documents
```
db.customers.remove({first_name:"Mary"});
//Delete only the First one
db.customers.remove({first_name:"Mary"} , {firstOne= true} );
```

* Select with Parameters
```
db.customers.find({first_name: "Mary"}) ; 
//OR Operator
db.customers.find($or: [{first_name: "Mary"} ,  {first_name: "Vykuntarao"} ) ; 
//Under the age of 45 
// $lt for lessthan 
// $gt for greater than
db.customers.find({age:{$lt:40} ) ; 

db.customers.find({"address.city":"Orlando"} ) ; 
```

* Sorting 
// 1 Ascending
// - 1 Descending  
db.customers.find().sort({"last_name") : 1 ) ; 

* Count 
```
db.customers.find().count() ; 
```

* Limit 
```
db.customers.find().limit(4) ; 
```

* ForEach
```
db.customers.find().forEach( 
                  function(doc) {
                     print ("First Name " doc.first_name)  
}) ; 
```

* Group By 

```
db.customer.aggregate([
		{"$group" : {_id:{first_name:"$first_name"}, count:{$sum:1}}} ])
	])
//Sort by “count”, descending order.

db.costumers.aggregate([
	{"$group" : 
		{_id:{first_name:"$first_name"}, count:{$sum:1}}
	}, 
	{$sort:{"count":-1}}
])
```





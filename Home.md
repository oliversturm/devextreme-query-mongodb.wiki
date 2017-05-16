## Querying a MongoDB collection using DevExtreme data store load parameters

The JavaScript library [DevExtreme](https://js.devexpress.com/) by [DevExpress](https://www.devexpress.com) includes a highly advanced [data layer](https://js.devexpress.com/Documentation/17_1/Guide/Data_Layer/Data_Layer/). Many of the complex data-bound UI widgets in the library utilize the data layer infrastructure to load server-provided data efficiently.

When data is loaded by a data source attached to a UI widget (or by code interaction with the data source), the underlying data store receives a call to its `load` function, and a parameter object is passed that I will refer to as [[loadOptions|loadOptions]]. If you implement a custom store to load data from your own server through a service interface, the server will (or should!) receive the [[loadOptions|loadOptions]] and query data accordingly.

The library **devextreme-query-mongodb** implements the required logic to query data from a MongoDB collection, parametrized by a DevExtreme [[loadOptions|loadOptions]] object.

### Requirements and installation

Please see [the main README](https://github.com/oliversturm/devextreme-query-mongodb/blob/master/README.md) for details on requirements and installation.

### Running queries

The [[Query API|QueryAPI]] is simple, it only supplies one call. The following block of code runs a query, assuming the MongoDB connection parameters are correct for your setup, and the collection `values` exists with items that have a `intval` field:

```js
const MongoClient = require("mongodb").MongoClient;
const query = require("devextreme-query-mongodb");

async function queryData() {
	MongoClient.connect("mongodb://localhost:27017/testdatabase", (err, db) => {
		const results = await query(db.collection("values"), {
			// This is the loadOptions object - pass in any valid parameters
			take: 10,
			filter: [ "intval", ">", 47 ],
			sort: [ { selector: "intval", desc: true }]
		});
		
		// Now "results" contains an array of ten or fewer documents from the 
		// "values" collection that have intval > 47, sorted descendingly by intval.
	});
}
```

Please see the [[Query API|QueryAPI]] page for more details.

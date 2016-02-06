# ElasticSearch

[ElasticSearch](https://www.elastic.co/) is a great data storage and analysis tool. It provides a simple [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) API to a database so that we can forego the painful process of implementing one from scratch. We will use ElasticSearch to store and retrieve all user data so that it can be accessed from anywhere, survive device wipes, and greatly improve interaction between users of the app.

For this tutorial, I recommend getting the Chrome add-on called [Sense](https://chrome.google.com/webstore/detail/sense-beta/lhjgkmllcaadmopgmanpapmpjgmfcfig?hl=en) to make it extremely easy to play with my instance of ElasticSearch. If you do not use Chrome, feel free to send http requests using `curl` or a similar tool.

## Using Sense

If you choose to install Sense, click its icon in the top right corner to open it. In the Server field, enter `http://elastic.vassi.li:9200` and click the green triangle to send the default GET query (keyboard shortcut is Ctrl+Enter or Cmd+Enter for Macs). The default GET query should look like this:

	GET _search
	{
		"query": {
			"match_all": {}
		}
	}

It searches for all items in all collections and returns everything. If everything goes well, you should see something like this in the right half of the window:

	{
		"took": 1,
		"timed_out": false,
		"_shards": {
			"total": 0,
			"successful": 0,
			"failed": 0
		},
		"hits": {
			"total": 0,
			"max_score": 0,
			"hits": []
		}
	}

If you do, ElasticSearch is working as intended.

### JSON

At this point, you've probably clued in that the requests to ElasticSearch and the responses from it are represented in the [JSON](https://en.wikipedia.org/wiki/JSON) format. If you're already familiar with JSON, please skip this section. If not, I'll try to explain it quickly. An object has a number of key-value pairs with colons in between. Keys are usually a string, but technically can by any other type. Values are often
* numbers, like 5 or 123.456,
* strings, like "foo",
* arrays, like [5, 123.456, "foo", ["nested", "arrays!"] ],
* other objects, like { "key": "value", "otherkey": { "nested": "objects!" } }

How those elements are accessed depends on the language whose ElasticSearch API you're using. In Javascript, elements of objects are referenced with a dot and array elements are referenced by an index in square brackets, like `myObject.myNestedObject.myArray[0]`. On a web platform, the object names may be encoded into the URL, like `http://example.com/myObject/myNestedObject/myArray/0`.

In JSON, whitespace does not matter. Any tabs, spaces, and line feeds (that are not in double-quotes, of course) are purely for readability purposes.

### HTTP Methods

You may have noticed that the default request in Sense begins with `GET`. This is one of the four major HTTP methods used in RESTful applications.

* **GET** - Retrieve information about an item, or a collection of items.
* **POST** - Create a new item in a collection.
* **PUT** - Update an existing item in a collection, or create one if it does not exist.
* **DELETE** - Remove an item.

Using these methods for their intended purpose is what makes a RESTful application easy to understand.

### Adding data to ElasticSearch

Let's add a new (old) game to ElasticSearch. We'll need to decide what collection structure to use. For now, let's put your game into `games/<your-username>` to indicate that you own this game. Paste this into the code window of Sense and hit go.

	POST games/your-username
	{
		"title": "Battletoads",
		"developer": "Rare",
		"release-year": 1991,
		"genres": ["beat-em-up", "platformer"],
		"platform": "NES",
		"condition": "mint"
	}

Let's run that `GET` command again to see our object in the database. Go to the History section of Sense, and retrieve the GET statement. You should see your object in the appropriate collection. Notice that ElasticSearch generated a unique ID for it, under the key "_id". This id is the best way to refer to your object from a container object, without duplicating the data.

### Editing data in ElasticSearch

You may want to change the value of a key, or add an existing key to an object. To do this, we should use `PUT`. Take note of the "_id" element of the item you want to edit. To use `PUT`, we'll need to target a particular item inside the collection. Now, let's add a description for the greatest video game of all time. Run this query in Sense:

	PUT games/your-username/item-id
	{
		"title": "Battletoads",
		"developer": "Rare",
		"release-year": 1991,
		"genres": ["beat-em-up", "platformer"],
		"platform": "NES",
		"condition": "mint",
		"description": "The Battletoads have to defeat the evil Dark Queen on her planet and to rescue their kidnapped partners, Pimple and Princess Angelica."
	}

replacing your-username with whatever you chose earlier and item-id with the id of the object in your collection. `GET` the data again to see your changes.

### Deleting data from ElasticSearch

Putting this game on your lending list was a huge mistake. After all, nobody else could treat this priceless artifact with the care it deserves. Let's delete it with the following query.

	DELETE games/your-username/item-id

Easy, right? The delete query doesn't even use JSON data. It searches for your object by its id and deletes it. Simple as simple could be.

### Searching data in ElasticSearch

ElasticSearch is a very powerful tool for searching. We can use all kinds of filters and maps to narrow down the amount of data it returns us. However, this is outside the scope of this tutorial.

## Using CURL

If using a Unix-like terminal makes you the happiest you've ever been, you can run all of the examples here through CURL. The syntax for that is as follows:

	curl -X<verb> "http://elastic.vassi.li:9200/<target>" -d'
	{
		"key": "value"
	}'

where the `<verb>` is one of the four HTTP methods in all caps and `<target>` is either the item or collection you want to target, like `games/your-username`, or `_search` when sending a search request.
**Scanamo** is a Scala library for DynamoDB developed by the Guardian.

### Operations
Screamo supports all the DynamoDB operations that interact with individual items in DynamoDB tables:
1. **Put** for adding a new item, or replacing an existing one
1. **Get** for retrieving an item by a fully specified key
1. **Delete** for removing an item
1. **Update** for updating some portion of the fields of an item, whilst leaving the rest as is
1. **Scan** for retrieving all elements of a table
1. **Query** for retrieving all elements with a given hash-key and a range key that matches some criteria

Scanamo supports making the requests synchronously & asynchronously with a client that implements the AmazonDynamoDB & AmazonDynamoDBAsync interface respectively.

If we have a client then the implementation of for executing the DynamoDb query is quite straightforward. the

Some of the examples are as follow:-

`def put(item: Item): Future[Option[Either[DynamoReadError, Item]]] =`
    `ScanamoAsync.put(client)(tableName)(item)`

  `get(id: Long): Future[Option[Either[DynamoReadError, Item]]] =`
    `ScanamoAsync.get[Item](client)(tableName)(UniqueKey(KeyEquals('id, id)))`

  `def delete(id: Long): Future[DeleteItemResult] =`
    `ScanamoAsync.delete[Item](client)(tableName)(UniqueKey(KeyEquals('id, id)))`

  `def readAll: Future[List[Either[DynamoReadError, Item]]] =`
    `ScanamoAsync.scan[Item](client)(tableName)`

Here, **id** is the partition key and there is no sort key in the example. More, here I am using the AsyncClient. If you want to use Sync-client then you have to use Scanamo object instead ScanamoAsync.
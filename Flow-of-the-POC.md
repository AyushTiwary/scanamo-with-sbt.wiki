1. I first created the trait called itemApi.
2. After creating the trait, gives its implementation in itemImpl (ItemImplementation).
3. Verify it through the test cases.

Test cases:-
### Global
In the test package i.e. "knoldus.models.global" there is the test cases called **ItemImplSpec** in which I am going to hit my actual dynamoDB.
**Points to Note:**
1. Before running the test cases, make sure you have a working internet connection.
2. A table already exists in your dynamoDB with the same schema as defined in the POC.
3. You have your aws access & secret key in at credentials.aws in the root of your system.

### Local
In the test package i.e. "knoldus.models.local" there is the test cases called **ItemImplSpec** in which I am going to hit my local dynamoDB.
**Points to Note:**
1. Make sure you have the downloadable version of DynamoDB is provided as an executable .jar file. If not you can download it from this [link.](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html)
2. Make sure Location for the localDynamoDB jar defined in the TestTrait in same as where you extract your jar.
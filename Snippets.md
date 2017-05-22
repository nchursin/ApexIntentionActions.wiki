* [`addMess`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#addmess) - Add Apex Page Message from Errors
* [`asse`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#asse) - Assert Equals
* [`assne`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#assne) - Assert Not Equals
* [`class`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#class) - New Class Signature
* [`classHeader`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#classheader) - Class Header for Java Docs
* [`const`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#const) - Private Static Variable
* [`datasaveresult`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#datasaveresult) - Save Result with iteration
* [`debug`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#debug) - System debug
* [`debugErr`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#debugerr) - System debug with log level Error
* [`dynSoql`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#dynsoql) - Dynamic Query with all the Fields
* [`else`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#else) - Else clause
* [`elseif`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#elseif) - Else If clause
* [`for`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#for) - Traditional FOR loop
* [`foreeach`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#foreeach) - Iterator-based FOR loop
* [`getParameter`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#getparameter) - Get Paramater from Current Page
* [`if`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#if) - Simple IF Condition
* [`ifIsBlank`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#ifisblank) - IF Condition with String isBlank
* [`ifIsNotBlank`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#ifisnotblank) - IF Condition with String isNotBlank
* [`ife`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#ife) - Simple IF ELSE Condition
* [`interface`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#interface) - Interface
* [`isBlank`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#isblank) - String isBlank
* [`isNotBlank`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#isnotblank) - String isNotBlank
* [`jsonDeserialize`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#jsondeserialize) - Deserialize JSON to object
* [`jsonDeserializeStrict`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#jsondeserializestrict) - Deserialize JSON to object (strict)
* [`jsonDeserializeUntyped`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#jsondeserializeuntyped) - Deserialize JSON to object (untyped)
* [`jsonSerialize`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#jsonserialize) - Serialize object to JSON
* [`methodHeader`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#methodheader) - Method Header for Java Docs
* [`newArr`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#newarr) - Instantiate a new Array
* [`newList`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#newlist) - Instantiate a new List
* [`newMap`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#newmap) - Instantiate a new Map
* [`newObj`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#newobj) - Instantiate a new Object
* [`newSet`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#newset) - Instantiate a new Set
* [`pm`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#pm) - Method
* [`prop`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#prop) - Property
* [`psm`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#psm) - Static Method
* [`soql`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#soql) - SOQL query
* [`soqlList`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#soqllist) - New List from SOQL
* [`soqlMap`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#soqlmap) - New Map from SOQL
* [`sp`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#sp) - Database Set Savepoint
* [`throw`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#throw) - Throw New Exception
* [`tryCatch`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#trycatch) - Simple TRY CATCH Condition
* [`tryCatchSavepoint`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#trycatchsavepoint) - Simple TRY CATCH Condition with savepoint and rollback
* [`while`](https://github.com/nchursin/ApexIntentionActions/wiki/Snippets#while) - While Loop

### Code Examples


#### addMess
Description: Add Apex Page Message from Errors

Example code: 

``` ApexPages.addMessage(new ApexPages.message(ApexPages.Severity.ERROR, result.getErrors()[0].getMessage())); ```



#### asse
Description: Assert Equals

Example code: 

``` System.assertEquals(expected, actual); ```



#### assne
Description: Assert Not Equals

Example code: 

``` System.assertNotEquals(expected, actual); ```



#### class
Description: New Class Signature

Example code: 

``` 
public class ClassName {
	
}
```



#### classHeader
Description: Class Header for Java Docs

Example code: 

``` 
/**
* @author John Doe (john.doe@developer.com)
* @version 1.0
* @description Awesome class
*
* 2017-06-15 : John Doe - Original
**/
```



#### const
Description: Private Static Variable

Example code: 

``` public static final String NAME = 'VALUE'; ```



#### datasaveresult
Description: Save Result with iteration

Example code: 

``` 
Database.SaveResult[] srList = Database.insert/update(sobjectList, false);

// Iterate through each returned result
for (Database.SaveResult sr : srList) {
	if (sr.isSuccess()) {
		// Operation was successful, so get the ID of the record that was processed
		System.debug('Successful insert/update} for object Id: ' + sr.getId());
	}
	else {
		// Operation failed, display all errors
		for(Database.Error err : sr.getErrors()) {
			System.debug(loggingLevel.Error, 'The following error has occurred.');
			System.debug(loggingLevel.Error, err.getStatusCode() + ': ' + err.getMessage());
			System.debug(loggingLevel.Error, 'object fields that affected this error: ' + err.getFields());
		}
	}
}
```



#### debug
Description: System debug

Example code: 

``` System.debug('object >>> ' + object); ```



#### debugErr
Description: System debug with log level Error

Example code:

``` System.debug(loggingLevel.Error, 'object >>> ' + object); ```



#### dynSoql
Description: Dynamic Query with all the Fields

Example code:

``` 
String query = 'SELECT ';
for(String fieldName : Schema.getGlobalDescribe().get(sObjectName).getDescribe().fields.getMap().keySet()) {
	query += fieldName + ', ';
}
query = query.left(query.lastIndexOf(','));
query += ' FROM ' + sObjectName + ' WHERE Id = \'' + sObjId + '\'';
List<sObjectName> sObjectList = (List<sObjectName>) Database.query(query);
```



#### else
Description: Else clause

Example code:

``` 
else {
	
}
```



#### elseif
Description: Else If clause

Example code:

``` 
else if (Condition) {
	
}
```



#### for
Description: Traditional FOR loop

Example code: 

```
for(Integer i = 0; i < sObjectList.size(); i++) {
	
}
```



#### foreeach
Description: Iterator-based FOR loop

Example code: 

```
for(sObject sObj: sObjList) {
	
}
```



#### getParameter
Description: Get Paramater from Current Page

Example code: 

```
String sObjId = ApexPages.currentPage().getParameters().get('Id');
```



#### if
Description: Simple IF Condition

Example code: 

```
if(condition) {
	
}
```



#### ifIsBlank
Description: IF Condition with String isBlank

Example code: 

```
if(String.isBlank(str)) {
	
}
```



#### ifIsNotBlank
Description: IF Condition with String isNotBlank

Example code: 

```
if(String.isNotBlank(str)) {
	
}
```



#### ifelse
Description: Simple IF ELSE Condition

Example code: 

```
if(condition) {
	// if true
} else {
	// if false
}
```



#### interface
Description: Interface

Example code: 

```
interface IInterfaceName {
	
}
```



#### isBlank
Description: String isBlank

Example code: 

```
String.isBlank(str)
```



#### isNotBlank
Description: String isNotBlank

Example code: 

```
String.isNotBlank(str)
```



#### jsonDeserialize
Description: Deserialize JSON to object

Example code: 

```
Object object = (Object) JSON.deserialize(json, Object.class);
```



#### jsonDeserializeStrict
Description: Deserialize JSON to object (strict)

Example code: 

```
Object object = (Object) JSON.deserializeStrict(json, Object.class);
```



#### jsonDeserializeUntyped
Description: Deserialize JSON to object (untyped)

Example code: 

```
Object object = JSON.deserializeUntyped(json);
```



#### jsonSerialize
Description: Serialize object to JSON

Example code: 

```
String json = JSON.serialize(object);
```



#### methodHeader
Description: Method Header for Java Docs

Example code: 

```
/**
 * @description A description of the function
 * @param Param data type Param description
 * @param Param data type Param description
 * @return Return data type Return description
 **/
```



#### newArr
Description: Instantiate a new Array

Example code: 

```
SObject[] sObjects = new SObject[]{};
```



#### newList
Description: Instantiate a new List

Example code: 

```
List<SObject> sObjectList = new List<SObject>();
```



#### newMap
Description: Instantiate a new Map

Example code: 

```
Map<Id, SObject> sObjectMap = new Map<Id, SObject>();
```



#### newObj
Description: Instantiate a new Object

Example code: 

```
Object variable = new Object();
```



#### newSet
Description: Instantiate a new Set

Example code: 

```
Set<SObject> sObjectSet = new Set<SObject>();
```



#### pm
Description: Method

Example code: 

```
private void MethodName(Type param) {
	
}
```



#### prop
Description: Property

Example code: 

```
public String variable;
```



#### psm
Description: Static Method

Example code: 

```
private static void MethodName(Type param) {
	
}
```



#### soql
Description: SOQL query

Example code: 

```
[
	SELECT Id, Name,  
	FROM sObject 
	WHERE Id =:sObjId
]
```



#### soqlList
Description: New List from SOQL

Example code: 

```
List<SObject> sObjectList = [SELECT Id, Name,  
					FROM SObject 
					WHERE Id =:sObjId
				];

```



#### soqlMap
Description: New Map from SOQL

Example code: 

```
Map<Id, SObject> sObjectMap = new Map<Id, SObject>([SELECT Id, Name,  
							FROM SObject 
							WHERE Id =:sObjId
						]);

```



#### sp
Description: Database Set Savepoint

Example code: 

```
Savepoint sp = Database.setSavepoint();
```



#### throw
Description: Throw New Exception

Example code: 

```
throw new Exception(parameters);
```



#### trycatch
Description: Simple TRY CATCH Condition

Example code: 

```
try {
	
} catch(Exception ex) {
	System.debug(ex.getMessage());
}
```



#### trycatchSavepoint
Description: Simple TRY CATCH Condition with savepoint and rollback

Example code: 

```
Savepoint sp = Database.setSavepoint();
try {
	
} catch(Exception ex) {
	Database.rollback(sp);
	System.debug(ex.getMessage());
}
```



#### while
Description: While Loop

Example code: 

```
while (Condition) {
	
}
```


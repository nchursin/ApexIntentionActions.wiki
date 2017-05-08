# Snippets

* [`addMess`](nchursin/ApexIntentionActions/wiki/Snippets#addMess)
* [`asse`](nchursin/ApexIntentionActions/wiki/Snippets#asse)
* [`assne`](nchursin/ApexIntentionActions/wiki/Snippets#assne)
* [`class`](nchursin/ApexIntentionActions/wiki/Snippets#class)
* [`classHeader`](nchursin/ApexIntentionActions/wiki/Snippets#classHeader)
* [`const`](nchursin/ApexIntentionActions/wiki/Snippets#const)
* [`database_saveresult`](nchursin/ApexIntentionActions/wiki/Snippets#database_saveresult)
* [`debug`](nchursin/ApexIntentionActions/wiki/Snippets#debug)
* [`debugErr`](nchursin/ApexIntentionActions/wiki/Snippets#debugErr)
* [`dynSoql`](nchursin/ApexIntentionActions/wiki/Snippets#dynSoql)
* [`else`](nchursin/ApexIntentionActions/wiki/Snippets#else)
* [`elseif`](nchursin/ApexIntentionActions/wiki/Snippets#elseif)
* [`for`](nchursin/ApexIntentionActions/wiki/Snippets#for)
* [`foreeach`](nchursin/ApexIntentionActions/wiki/Snippets#foreeach)
* [`getParameter`](nchursin/ApexIntentionActions/wiki/Snippets#getParameter)
* [`if`](nchursin/ApexIntentionActions/wiki/Snippets#if)
* [`ifIsBlank`](nchursin/ApexIntentionActions/wiki/Snippets#ifIsBlank)
* [`ifIsNotBlank`](nchursin/ApexIntentionActions/wiki/Snippets#ifIsNotBlank)
* [`ife`](nchursin/ApexIntentionActions/wiki/Snippets#ife)
* [`interface`](nchursin/ApexIntentionActions/wiki/Snippets#interface)
* [`isBlank`](nchursin/ApexIntentionActions/wiki/Snippets#isBlank)
* [`isNotBlank`](nchursin/ApexIntentionActions/wiki/Snippets#isNotBlank)
* [`jsonDeserialize`](nchursin/ApexIntentionActions/wiki/Snippets#jsonDeserialize)
* [`jsonDeserializeStrict`](nchursin/ApexIntentionActions/wiki/Snippets#jsonDeserializeStrict)
* [`jsonDeserializeUntyped`](nchursin/ApexIntentionActions/wiki/Snippets#jsonDeserializeUntyped)
* [`jsonSerialize`](nchursin/ApexIntentionActions/wiki/Snippets#jsonSerialize)
* [`methodHeader`](nchursin/ApexIntentionActions/wiki/Snippets#methodHeader)
* [`newArr`](nchursin/ApexIntentionActions/wiki/Snippets#newArr)
* [`newList`](nchursin/ApexIntentionActions/wiki/Snippets#newList)
* [`newMap`](nchursin/ApexIntentionActions/wiki/Snippets#newMap)
* [`newObj`](nchursin/ApexIntentionActions/wiki/Snippets#newObj)
* [`newSet`](nchursin/ApexIntentionActions/wiki/Snippets#newSet)
* [`pm`](nchursin/ApexIntentionActions/wiki/Snippets#pm)
* [`prop`](nchursin/ApexIntentionActions/wiki/Snippets#prop)
* [`psm`](nchursin/ApexIntentionActions/wiki/Snippets#psm)
* [`soql`](nchursin/ApexIntentionActions/wiki/Snippets#soql)
* [`soqlList`](nchursin/ApexIntentionActions/wiki/Snippets#soqlList)
* [`soqlMap`](nchursin/ApexIntentionActions/wiki/Snippets#soqlMap)
* [`sp`](nchursin/ApexIntentionActions/wiki/Snippets#sp)
* [`throw`](nchursin/ApexIntentionActions/wiki/Snippets#throw)
* [`tryCatch`](nchursin/ApexIntentionActions/wiki/Snippets#tryCatch)
* [`tryCatchSavepoint`](nchursin/ApexIntentionActions/wiki/Snippets#tryCatchSavepoint)
* [`while`](nchursin/ApexIntentionActions/wiki/Snippets#while)

### Code Examples


#### addMess
Example code: 

``` ApexPages.addMessage(new ApexPages.message(ApexPages.Severity.ERROR, result.getErrors()[0].getMessage())); ```



#### asse
Example code: 

``` System.assertEquals(expected, actual); ```



#### assne
Example code: 

``` System.assertNotEquals(expected, actual); ```



#### class
Example code: 

``` 
public class ClassName {
	
}
```



#### classHeader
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
Example code: 

``` public static final String NAME = 'VALUE'; ```



#### database_saveresult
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
Example code: 

``` System.debug('object >>> ' + object); ```



#### debugErr
Example code:

``` System.debug(loggingLevel.Error, 'object >>> ' + object); ```



#### dynSoql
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
Example code:

``` 
else {
	
}
```



#### elseif
Example code:

``` 
else if (Condition) {
	
}
```



#### for
Example code: 

```
for(Integer i = 0; i < sObjectList.size(); i++) {
	
}
```



#### foreeach
Example code: 

```
for(sObject sObj: sObjList) {
	
}
```



#### getParameter
Example code: 

```
String sObjId = ApexPages.currentPage().getParameters().get('Id');
```



#### if
Example code: 

```
if(condition) {
	
}
```



#### ifIsBlank
Example code: 

```
if(String.isBlank(str)) {
	
}
```



#### ifIsNotBlank
Example code: 

```
if(String.isNotBlank(str)) {
	
}
```



#### ifelse
Example code: 

```
if(condition) {
	// if true
} else {
	// if false
}
```



#### interface
Example code: 

```
interface IInterfaceName {
	
}
```



#### isBlank
Example code: 

```
String.isBlank(str)
```



#### isNotBlank
Example code: 

```
String.isNotBlank(str)
```



#### jsonDeserialize
Example code: 

```
Object object = (Object) JSON.deserialize(json, Object.class);
```



#### jsonDeserializeStrict
Example code: 

```
Object object = (Object) JSON.deserializeStrict(json, Object.class);
```



#### jsonDeserializeUntyped
Example code: 

```
Object object = JSON.deserializeUntyped(json);
```



#### jsonSerialize
Example code: 

```
String json = JSON.serialize(object);
```



#### methodHeader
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
Example code: 

```
SObject[] sObjects = new SObject[]{};
```



#### newList
Example code: 

```
List<SObject> sObjectList = new List<SObject>();
```



#### newMap
Example code: 

```
Map<Id, SObject> sObjectMap = new Map<Id, SObject>();
```



#### newObj
Example code: 

```
Object variable = new Object();
```



#### newSet
Example code: 

```
Set<SObject> sObjectSet = new Set<SObject>();
```



#### pm
Example code: 

```
private void MethodName(Type param) {
	
}
```



#### prop
Example code: 

```
public String variable;
```



#### psm
Example code: 

```
private static void MethodName(Type param) {
	
}
```



#### soql
Example code: 

```
[
	SELECT Id, Name,  
	FROM sObject 
	WHERE Id =:sObjId
]
```



#### soqlList
Example code: 

```
List<SObject> sObjectList = [SELECT Id, Name,  
											FROM SObject 
											WHERE Id =:sObjId
										];

```



#### soqlMap
Example code: 

```
Map<Id, SObject> sObjectMap = new Map<Id, SObject>([SELECT Id, Name,  
														FROM SObject 
														WHERE Id =:sObjId
													]);

```



#### sp
Example code: 

```
Savepoint sp = Database.setSavepoint();
```



#### throw
Example code: 

```
throw new Exception(parameters);
```



#### trycatch
Example code: 

```
try {
	
} catch(Exception ex) {
	System.debug(ex.getMessage());
}
```



#### trycatchSavepoint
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
Example code: 

```
while (Condition) {
	
}
```


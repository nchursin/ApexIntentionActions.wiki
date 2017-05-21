## Description
__Add setter__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. Also there shouldn't be any setter defined already. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
The action will create the following code:
```apex
public /*(static if prop is static)*/ void set<PropertyName>(<PropertyType> value){
	this.propertyName = value; // (this. will only resent for non-static properties)
}
```
For line `public Boolean boolProperty;` the following method will be created:
```apex
public void setBoolProperty(Boolean value) {
	this.boolProperty = value;
}
```

## Hotkey
Default keyboard shortcut for this action is `Ctrl+M, S` (`⌘+M, S` on Mac).
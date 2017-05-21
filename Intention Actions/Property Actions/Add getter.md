## Description
__Add getter__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. Also there shouldn't be any getter defined already. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
The action will create the following code:
```apex
public /*(static if prop is static)*/ <PropertyType> get<PropertyName>(){
	return this.propertyName; // (this. will only resent for non-static properties)
}
```
For line `public Boolean boolProperty;` the following method will be created:
```apex
public Boolean getBoolProperty() {
	return this.boolProperty;
}
```

## Hotkey
Default keyboard shortcut for this action is `Ctrl+M, G` (`⌘+M, G` on Mac).
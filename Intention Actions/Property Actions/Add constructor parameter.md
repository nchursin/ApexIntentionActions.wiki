## Description
__Add constructor parameter__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. It's a defect and I'm working on it. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
If a class hass no constructors one will be generated via 
[`Add constructor`](https://github.com/nchursin/ApexIntentionActions/wiki/Add-constructor)
action.

This action will create the following code:
```apex
public <ClassName>(<PropertyType> <propertyName>) {
	this.<propertyName> = <propertyName>;
	// construct
}
```
For line `public Boolean boolProperty;` in class `ExampleClass` the following method will be created:
```apex
public ExampleClass(Boolean boolProperty) {
	this.boolProperty = boolProperty;
	// construct
}
```
If there is a constructor with params, this action will add new parameters.
Right now it adds parameter to the first constructor in a row. Next release will fix this, you'll be able to choose which constructor you want to add parameter to.

## Hotkey
Default keyboard shortcut for this action is `Ctrl+M, Ctrl+P` (`⌘+M, ⌘+P` on Mac).
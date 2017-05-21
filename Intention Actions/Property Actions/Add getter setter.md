## Description
__Add getter and setter__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. Also there shouldn't be any setter or getter defined already. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
The action just calls both 
[`Add getter`](https://github.com/nchursin/ApexIntentionActions/wiki/Add-getter)
 and 
[`Add setter`](https://github.com/nchursin/ApexIntentionActions/wiki/Add-setter),
so it will generate the same code as both of them separately.
For line `public Boolean boolProperty;` the following methods will be created:
```apex
public Boolean getBoolProperty() {
	return this.boolProperty;
}

public void setBoolProperty(Boolean value) {
	this.boolProperty = value;
}
```

## Hotkey
There are two shortcuts for this action.
Default keyboard shortcuts for this action is `Ctrl+M, Ctrl+S` or `Ctrl+M, Ctrl+G` (`⌘+M, ⌘+S` or `⌘+M, ⌘+G` on Mac).
## Description
__Add { get; set; }__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
The action will simply add `{ get; set; }` to the end of line replacing `;`.
For line `public Boolean boolProperty;` the following method will be created:
```apex
public Boolean boolProperty { get; set; }
```

## Hotkey
There are two shortcuts for this action.
Default keyboard shortcuts for this action is `Ctrl+M, Alt+S` or `Ctrl+M, Alt+G` (`⌘+M, Alt+S` or `⌘+M, Alt+G` on Mac).
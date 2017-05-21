## Description
__Add { get; set; }__ can be performed on a line which defines a property, but doesn't have `{ get; set; }`. E.g.
```apex
	public Boolean boolProperty;
```

## Code generation
The action will simply add `{ public get; public set; }` to the end of line replacing `;`.
For line `public Boolean boolProperty;` the following method will be created:
```apex
public Boolean boolProperty { public get; public set; }
```

## Customization
By default this action will mention access level for `{ get; set; }` like this:
```apex
public Boolean boolProperty { public get; public set; }
```
And allow you to change access level the *snippet way*

But you can turn it off to make `{ get; set; }` inherit access level of the property:
```apex
public Boolean boolProperty { get; set; }
```
To do this use `Preferences: Apex Intention Actions – User` command and change the `generate_access_get_set` to false:
```
...
"generate_access_get_set": false,
...
```

## Hotkey
There are two shortcuts for this action.
Default keyboard shortcuts for this action is `Ctrl+M, Alt+S` or `Ctrl+M, Alt+G` (`⌘+M, Alt+S` or `⌘+M, Alt+G` on Mac).
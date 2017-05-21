## Description
__Add constructor__ can be performed on a line which defines a class. The class should have no constructor defined. E.g.
```apex
	public class ExampleClass {
		
	}
```

## Code generation
The action will create the following code:
```apex
public class <ClassName> {
	public <ClassName>() {
		// construct
	}
}
```
For the example code above the following code will be generated:
```apex
public class ExampleClass {
	public ExampleClass() {
		// construct
	}
}
```

## Hotkey
Default keyboard shortcut for this action is `Ctrl+M, C` (`⌘+M, C` on Mac).
## Description
__Add initializer__ can be performed on a line which defines a class. The class should have no initializer defined. E.g.
```apex
	public class ExampleClass {
		
	}
```

## Code generation
If there is no constructor to call `init` method `Add constructor` action will be called.

For the example code above the following code will be generated:
```apex
public class ExampleClass {
	public ExampleClass() {
		// construct
		init();
	}

	private void init() {
		// initializer code
	}
}
```

## Hotkey
Default keyboard shortcut for this action is `Ctrl+M, I` (`⌘+M, I` on Mac).
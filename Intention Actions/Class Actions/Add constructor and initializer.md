## Description
__Add constructor and initializer__ can be performed on a line which defines a class. he class should have no constructor or initialzer already defined. E.g.
```apex
	public class ExampleClass {
		
	}
```

## Code generation
The action just calls both 
[`Add constructor`](https://github.com/nchursin/ApexIntentionActions/wiki/Add-constructor)
 and 
[`Add initializer`](https://github.com/nchursin/ApexIntentionActions/wiki/Add-initializer),
so it will generate the same code as both of them separately.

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
There are two shortcuts for this action.
Default keyboard shortcuts for this action is `Ctrl+M, Ctrl+C` or `Ctrl+M, Ctrl+I` (`⌘+M, ⌘+C` or `⌘+M, ⌘+I` on Mac).
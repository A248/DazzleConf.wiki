You aren't limited to strings, integers, booleans, and the like. As long as you can implement a `ValueSerialiser` for your type, you can use it in your configuration.

### The Config

```java
public interface Config {

	@ConfDefault.DefaultString("default value")
	CustomType customType();
}
```

### The ValueSerialiser implementation

```java
public class MyCustomSerializer implements ValueSerialiser<CustomType> {
	@Override
	public Class<CustomType> getTargetClass() {
		return CustomType.class;
	}

	@Override
	public CustomType deserialise(FlexibleType flexibleType) throws BadValueException {
		// Convert from a String -> CustomType
		String value = flexibleType.getString();
		return new CustomType(value);
	}

	@Override
	public Object serialise(CustomType value, Decomposer decomposer) {
		// Convert from a CustomType -> String
		return value.stringValue();
	}
}
```

### Putting it all together

This example uses Hocon.

```java
		ConfigurationOptions options = new ConfigurationOptions.Builder()
				.addSerialiser(new MyCustomSerializer())
				.build();
		return HoconConfigurationFactory.create(Config.class, options).loadDefaults();
```


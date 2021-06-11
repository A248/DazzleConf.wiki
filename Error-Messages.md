Loading a configuration can fail for various reasons.

Standardization of all error messages is a work-in-progress. Of the error messages which have been standardized, a number is available.

## User-Caused Errors

### Codes

None standardized so far

## Developer-Caused Errors

Usually these are thrown with *IllDefinedConfigException*. Software developers are responsible for fixing them.

### Codes

* D01 - The loaded configuration data contained a plain object where a configuration section was expected.
  * This happens when you mix plain config entries with configuration sections in a way which doesn't make sense.
  * Consider this example. The keys of the entries conflict with each other. It isn't possible for "keyOne" to be both a configuration section and a string value at the same time.
```
@ConfKey("keyOne")
@ConfDefault.DefaultString("some")
String string();

@ConfKey("keyOne.subKey")
@ConfDefault.DefaultString("other")
String otherString();
```

* D02 – One configuration object replaced another. This often happens for the same reasons as D01, however, the symptom is slightly different.

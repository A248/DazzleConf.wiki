## The Typical Way - @ConfDefault annotations

Define a config interface. Add methods corresponding to config options.

Then, to define default values, add @DefaultString, @DefaultBoolean, @DefaultInteger, etc. Do this for every entry. Now you can load the default configuration with factory.loadDefaults(), and save it in whatever which way.

Pros:

* Everything is in on place, in the config interface. Default values are right next to their options.
* Everything is specified once.

Cons:

* Some limitations on comments, depending on which format you use.

## The Other Way - Defaults in a resource file

Define a config interface. Add methods corresponding to config options.

To define default values, instead of using annotations, we'll go back and create a resource file for our configuration (for example, config.yml). In this config.yml, you have to be careful to ensure that the config you write is valid and up-to-date with the config interface.

You'll need to **avoid** calling factory.loadDefaults(), since loadDefaults() relies on the @ConfDefault annotations.

Pros:

* More powerful. Supports empty line breaks between config options.
* When saving the default config, the config entries can be ordered in the same way they were declared in the resource file.

Cons:

* More work. Requires specifying each config option twice. Must be careful to ensure the default config is valid.

### Example

To load default values, you will need to use the `ConfigurationFactory` directly, along with the `InputStream` of your resource. Here is an example which behaves similarly to `ConfigurationHelper`.

```java
public final class ResourceConfigManager<C> {

	private final Path configFile;
	private final String resource;
	private final ConfigurationFactory<C> factory;
	private volatile C configData;

	public ResourceConfigManager(Path configFile, String resource, ConfigurationFactory<C> factory) {
		this.configFile = configFile;
		this.resource = resource;
		this.factory = factory;
	}

	public static <C> ResourceConfigManager<C> create(Path configFile, String resource, Class<C> configClass) {
		// Hocon example
		ConfigurationFactory<C> configFactory = HoconConfigurationFactory.create(
				configClass,
				ConfigurationOptions.defaults());
		return new ResourceConfigManager<>(configFile, resource, configFactory);
	}

	private InputStream obtainDefaultResource() {
		return getClass().getResourceAsStream("/" + resource);
	}
	
	private C loadDefaultsFromResource() {
		try (InputStream resourceStream = obtainDefaultResource()) {
			return factory.load(resourceStream);
		} catch (IOException ex) {
			throw new UncheckedIOException(ex);
		} catch (InvalidConfigException ex) {
			throw new IllDefinedConfigException("Default config resource is broken", ex);
		}
	}

	private C reloadConfigData() throws IOException, InvalidConfigException {
		// Create parent directory if it does not exist
		Path parentDir = configFile.toAbsolutePath().getParent();
		if (parentDir != null) {
			Files.createDirectories(parentDir);
		}

		C defaults = loadDefaultsFromResource();

		if (!Files.exists(configFile)) {

			// Copy default config data
			try (FileChannel fileChannel = FileChannel.open(configFile, StandardOpenOption.CREATE_NEW, StandardOpenOption.WRITE);
				 InputStream defaultResource = obtainDefaultResource();
				 ReadableByteChannel defaultResourceChannel = Channels.newChannel(defaultResource)) {
				
				fileChannel.transferFrom(defaultResourceChannel, 0, Long.MAX_VALUE);
			}
			return defaults;
		}

		C loadedData;
		try (FileChannel fileChannel = FileChannel.open(configFile, StandardOpenOption.READ)) {
			loadedData = factory.load(fileChannel, defaults);
		}
		if (loadedData instanceof AuxiliaryKeys) {
			// Update config with latest keys
			try (FileChannel fileChannel = FileChannel.open(configFile,
					StandardOpenOption.WRITE, StandardOpenOption.TRUNCATE_EXISTING)) {
				factory.write(loadedData, fileChannel);
			}
		}
		return loadedData;
	}

	public void reloadConfig() {
		try {
			configData = reloadConfigData();
		} catch (IOException ex) {
			throw new UncheckedIOException(ex);

		} catch (ConfigFormatSyntaxException ex) {
			configData = loadDefaultsFromResource();
			System.err.println("The HOCON syntax in your configuration is invalid.");
			ex.printStackTrace();

		} catch (InvalidConfigException ex) {
			configData = loadDefaultsFromResource();
			System.err.println("One of the values in your configuration is not valid. "
					+ "Check to make sure you have specified the right data types.");
			ex.printStackTrace();
		}
	}

	public C getConfigData() {
		C configData = this.configData;
		if (configData == null) {
			throw new IllegalStateException("Configuration has not been loaded yet");
		}
		return configData;
	}
}
```

Usage:

```java
Path configFile = Path.of("config.yml");
String resourceName = "config.yml";
ResourceConfigManager<Config> configManager = ResourceConfigManager.create(configFile, resourceName, Config.class);
configManager.reloadConfig();
Config config = configManager.getConfigData();
```
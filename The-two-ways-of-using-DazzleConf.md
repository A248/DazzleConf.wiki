## The Typical Way - @ConfDefault annotations

Define a config interface. Add methods corresponding to config options.

Then, to define default values, add @DefaultString, @DefaultBoolean, @DefaultInteger, etc. Do this for every entry. Now you can load the default configuration with factory.loadDefaults(), and save it in whatever which way.

Pros:

* Everything is in on place, in the config interface. Default values are right next to their options.
* Everything is specified once.

Cons:

* Some limitations on default annotations. See https://github.com/A248/DazzleConf/issues/5
* Some limitations on comments.

## The Other Way - Defaults in a resource file

Define a config interface. Add methods corresponding to config options.

Now, to define default values. Instead of using annotations, we'll go back and create a resource file for our configuration (for example, config.yml). In this config.yml, you have to be careful to ensure that the config options in the interface match the keys of the default configuration.

Additionally, you'll need to avoid calling factory.loadDefaults(), since loadDefaults relies on the @ConfDefault annotations.

Pros:

* Somewhat more powerful. Supports empty line breaks between config options.
* When saving the default config, the config entries are ordered in the same way they were declared in the resource file.

Cons:

* More work. Requires specifying each config option twice. Must be careful to ensure the default config is valid.
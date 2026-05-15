---
layout: page
title: Configuration
description: >
  Create a simple Config file
hide_description: false
sitemap: false
---

## General

Registered Config files will be saved in the default config directory, most times `config/`.

0. this unordered seed list will be replaced by toc as unordered list
{:toc}

## Structure

Effectively every class that implements `Config`{:.language-java .highlight} can be read as Configuration.
It's highly recommended to override the `getName()`{:.language-java .highlight} method to save performance!

The following example configuration class...

~~~java
public final class ImplConfig implements Config {
    public boolean someBoolean = true;
    public List<String> someList = new ArrayList<>() {
        {
            add("123");
        }
    };
    @Synchronize
    public String syncedValue = "";

    @Override
    public String getName() {
        return TestMod.MODID;
    }
}
~~~

...will result in the following json file:

~~~json
{
  "someBoolean": true,
  "someList": [
    "123"
  ],
  "syncedValue": ""
}
~~~

You'll notice, the fields will be read and interpreted as keys. The values you defined will be the default values and will be overwritten by the values of the generated json file.

## Registering

You also need to register the config file for craftedcore, to be recognized:

~~~java
class TestMod {
    public static final String MODID = "testmod";
    public static final ImplConfig CONFIG = ConfigLoader.read(MODID, ImplConfig.class);
}
~~~

To avoid duplicate configs, most modders use their modid as config name!
{:.note}

## Synchronized Values

By annotating config files with `@Synchronize`{:.language-java .highlight}, the config value will be send to the clients when they join. After they leave, their client value will be restored.

## Useful methods

* `CONFIG.getName()`{:.language-java .highlight .heading.flip-title} --- returns the config name
* `CONFIG.getPath()`{:.language-java .highlight .heading.flip-title} --- returns the path where the config file is saved
* `CONFIG.save()`{:.language-java .highlight .heading.flip-title} --- saves the current values to the json file, recommended, if the values are changed on the runtime
* `CONFIG.sendToPlayer(player)`{:.language-java .highlight .heading.flip-title} --- re-syncs the `@Synchronize`{:.language-java .highlight} fields to the specified player
* `CONFIG.sendToPlayers(serverLavel)`{:.language-java .highlight .heading.flip-title} --- re-syncs the `@Synchronize`{:.language-java .highlight} fields to every player registered in the `ServerLevel`{:.language-java .highlight}
* `ConfigLoader.getConfigSyncTag(config)`{:.language-java .highlight .heading.flip-title} --- returns the `CompoundTag`{:.language-java .highlight} reads the `@Synchronize`{:.language-java .highlight} fields in the specified config and creates a `CompoundTag`{:.language-java .highlight} containing them
* `ConfigLoader.sendConfigSyncPackages(player)`{:.language-java .highlight .heading.flip-title} --- rre-syncs every config to the specified player
* `ConfigLoader.getConfigByName(name)`{:.language-java .highlight .heading.flip-title} --- returns the config, registered with the specified name or `null`{:.language-java .highlight}, if no config was found
* `ConfigLoader.getConfigNames(config)`{:.language-java .highlight .heading.flip-title} --- returns every config name, that matches the specified config <strong>UNSTABLE</strong>

Continue with [Networking](/docs/craftedcore/Networking){:.heading.flip-title}
{:.read-more}
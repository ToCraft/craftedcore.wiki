---
layout: page
title: Platform Tools
description: >
  Platform-specific tools
hide_description: false
sitemap: false
---

0. this unordered seed list will be replaced by toc as unordered list
{:toc}

### is mod loaded

Check, whether a mod with the specified modid is loaded

~~~java
PlatformData.isModLoaded(modid);
~~~

### get mod version

Returns the mod version, parsed as `ModuleDescriptor.Version`, if a mod with the specified id was found.

~~~java
PlatformData.getModVersion(modid);
~~~

### get environment

Returns the `EnvType` on Fabric-like and `Dist` on Forge-like mod-loaders.

~~~java
PlatformData.getEnv();
~~~

### get config path

Returns the `Path`, where all the mod configurations should be stored.

~~~java
PlatformData.getConfigPath();
~~~

### get mod loader id

Returns an enum value, where valid values are `FABRIC, FORGE, NEOFORGE, OTHER`.

~~~java
PlatformData.getModLoaderId();
~~~

Continue with [Version Checker](/docs/craftedcore/VersionChecker){:.heading.flip-title}
{:.read-more}

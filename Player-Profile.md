---
layout: page
title: Player Profile
description: >
  Get Player Data from Mojang's API
hide_description: false
sitemap: false
---

0. this unordered seed list will be replaced by toc as unordered list
{:toc}

This class uses [Mojang's API] to fetch general data about players.

## Data

* `name`{:.heading.flip-title} --- The current Player Name
* `id`{:.heading.flip-title} --- The UUID of the Player
* `skin`{:.heading.flip-title} --- The URL where the skin image is saved
* `isSlim`{:.heading.flip-title} --- Whether the skin is slim or normal
* `cape`{:.heading.flip-title} --- The URL where the cape image is saved
* `getSkinId()`{:.heading.flip-title} --- Caches the `skin` image and auto-assigns an `ResourceLocation`{:.language-java.highlight} to it
* `getCapeId()`{:.heading.flip-title} --- Caches the `cape` image and auto-assigns an `ResourceLocation`{:.language-java.highlight} to it

## Get Player ID

To get the UUID of a player by it's name, you can use:
~~~java
PlayerProfile.getUUID(playerName);
~~~

This method can be very slow since tries to fetch the data from [Mojang's API], if it wasn't already cached and can therefore take quite some time. Consider running it asynchronous by using `CompletableFuture.runAsync(() -> PlayerProfile.getUUID(playerName););`{:.language-java .highlight}
{:.note}

You might as well only ask for the cached values, but it might return `null`{:.language-java .highlight}s if the value wasn't already cached.
~~~java
PlayerProfile.getCachedId(playerName);
~~~

## Get Player Profile

To get the whole Player Profile of a player, you can use:
~~~java
PlayerProfile.ofName(playerName); // by Player name as String, auto-runs getUUID(playerName) and ofId(playerId)!
PlayerProfile.ofId(playerID); // by Player ID as UUID
~~~

This methods can be very slow since tries to fetch the data from [Mojang's API], if it wasn't already cached and can therefore take quite some time. Consider running it asynchronous by using `CompletableFuture.runAsync(() -> PlayerProfile.ofId(playerName););`{:.language-java .highlight}
{:.note}

You might as well only ask for the cached values, but it might return `null`{:.language-java .highlight}s if the value wasn't already cached.
~~~java
PlayerProfile.getCachedProfile(playerName); // by Player name as String
PlayerProfile.getCachedProfile(playerID); // by Player ID as UUID
~~~

Continue with [Synchronized Reload Listener](/docs/craftedcore/Synchronized-Reload-Listener){:.heading.flip-title}
{:.read-more}

[Mojang's API]: https://wiki.vg/Mojang_API
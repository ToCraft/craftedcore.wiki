---
layout: page
title: Player Data
description: >
  Register and access custom player data
hide_description: false
sitemap: false
---

0. this unordered seed list will be replaced by toc as unordered list
{:toc}

## Registering a custom player data tag

First, you need to register a tag in the player data that should be watched.
~~~java
PlayerDataRegistry.registerKey(key, persistent, sync);
~~~

`key` is the Tag Key in the NBT Data of the Player.
`persistent` means the key will be restored when the player respawns and [keepInventory](https://minecraft.wiki/w/Game_rule) is `false`.
When `sync` is `true`, the value will be synced to all clients.

Or, if you want to specificy, whether it should just sync to it's owner instead of all players, you can use the following code:
~~~java
PlayerDataRegistry.registerKey(key, persistent, syncToSelf, syncsToAll);
~~~

## Check if Key is registered

You can use `PlayerDataRegistry.isKeyRegistered(key)`{:.language-java .highlight} to check if your key is registered.

~~~java
PlayerDataRegistry.keySet().contains(key);
~~~

## Check if persistent / syncs

You can use `PlayerDataRegistry.isKeyPersistent(key)`{:.language-java .highlight} to check if a key is persistent and `PlayerDataRegistry.shouldSyncKey(key)`{:.language-java .highlight} to check if a key syncs to all clients.
To check if your key syncs to the owner of the nbt tag, use `PlayerDataRegistry.shouldSyncTagToSelf(key)`{:.language-java .highlight} and to check, whether it should sync to other players, use `PlayerDataRegistry.shouldSyncTagToAll(key)`{:.language-java .highlight}.

## Get Tag from Player

Get the Tag value for the specified key.

Requires the tag to be [registered](#registering-a-custom-player-data-tag)!
{:.note}

~~~java
PlayerDataRegistry.readTag(player, key);
~~~

## Set Tag for Player

Set the Tag value for the specified key.

Requires the tag to be [registered](#registering-a-custom-player-data-tag)!
{:.note}

~~~java
PlayerDataRegistry.writeTag(player, key, value);
~~~

Continue with [Player Profile](/docs/craftedcore/Player-Profile){:.heading.flip-title}
{:.read-more}

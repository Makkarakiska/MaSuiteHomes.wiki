This is a list of commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/home <home> [player]` 
**Permissions:** 
* `masuitehomes.home.teleport` - permission to teleport to home
* `masuitehomes.cooldown.override` - permission to override cooldown
* `masuitehomes.warmup.override` - permission to override cooldown

**Arguments:**
* `home` name of the home
* `player` optional parameter to teleport to other player's home. 
    * **Requires** ``masuitehomes.home.teleport.other`` permission

**Description:** Teleports to the specified home. If player is given, it will teleport to player's home.

***

##### `/sethome <home> [player]` 
**Permissions:**    
* `masuitehomes.home.set` - permission to set home  
* `masuitehomes.home.limit.global.LIMIT` - limits player's global home amount (Replace `LIMIT` with a number). Use `*` to give unlimited homes.  
* `masuitehomes.home.limit.server.LIMIT` - limits player's server home amount (Replace `LIMIT` with a number). Use `*` to give unlimited homes.
 
**Arguments:**
* `home` name of the home
* `player` optional parameter to set other player's home
    * **Requires** ``masuitehomes.home.set.other`` permission

**Description:** Creates or updates a home point. If player is given, there will be created or updated other player's home.

***

##### `/delhome <home> [player]` 
**Permission:** `masuitehomes.home.delete` - permission to set home  
**Arguments:**
* `home` name of the home
* `player` optional parameter to delete other player's home
    * **Requires** ``masuitehomes.home.delete.other`` permission

**Description:** Deletes specified home point. If player is given, other player's home will be deleted. 

***

##### `/homes [player]` 
**Permission:** `masuitehomes.home.list` - permission to list homes  
**Arguments:**
* `player` optional parameter to list other player's homes
    * **Requires** ``masuitehomes.home.list.other`` permission

**Description:** List homes. If player is given, other player's homes will be listed. 


# BetterSocialAPI
BetterSocialAPI can be used to make some checks and get data from players.
## `com.alonsoaliaga.bettersocial.api.BetterSocialAPI`
### Available methods
### `List<String> getAvailableSocial()`
+ Returns available social media identifiers.
### `boolean hasSocialLinked(UUID uuid, String socialIdentifier)`
+ Returns if online player has the specified social media linked. Returns false if social identifier is not valid, player if offline.
### `boolean hasSocialLinked(UUID uuid)`
+ Returns if online player has at least one social media linked.
### `boolean isRegistered(UUID uuid)`
+ Returns whether or not uuid is registered.
### `boolean isRegistered(String playername)`
+ Returns whether or not playername is registered.
### `HashMap<String,String> getLinkedSocial(UUID uuid, boolean checkDatabase)`
+ Returns linked social media for uuid. Returns null if player is offline or is not registered in database.

### Available events
### `PlayerRegisterEvent`
+ When player is registered in database for the first time.
### `SocialLinkEvent`
+ When player links his social media.
### `SocialUnlinkEvent`
+ When player unlinks his social media. (Right click on the item)
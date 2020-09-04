## How to create new social media? (items)
New items created will also **CREATE** a new column in database with the identifier as column name.\
Identifier is **ALWAYS** lowercase internally, so don't use discord, Discord, DISCORD, DiscorD, etc..\
\
To create new social media items simply follow the following format:
```yml
Social: #Main section
  #This is the identifier. This will must be the same in all servers for the same network.
  #If this is NOT the same. The media will NOT be loaded and will appear like it's not selected.
  twitter:
    Enabled: true #Enabled?
    Slot: 10 #The slot of course
    #Custom texture, find one here https://minecraft-heads.com/custom-heads
    Texture: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvY2M3NDVhMDZmNTM3YWVhODA1MDU1NTkxNDllYTE2YmQ0YTg0ZDQ0OTFmMTIyMjY4MThjMzg4MWMwOGU4NjBmYyJ9fX0="
    #Regex to validate player input
    Regex: '^(http(s)?:\/\/|)(?:www\.)?twitter\.com\/([a-zA-Z0-9_]{1,30})$' #If you don't understand what it is DO NOT MODIFY. If you want to accept every input, just set to "none"
    #Message if wrong input
    Wrong-input: "&cInvalid input! You must enter a link like: www.twitter.com/YourNetwork"
    #Set to true ONLY if the input is a URL.
    Clickable: true #This option will add a clickable text if server type is spigot (Not supported in any other server type)
    #Display name
    Displayname: "&bTwitter"
    #This message will contain the social link or value. Available placeholders:
    #{PLAYER} player that reads the text. {TARGET} player name that owns the social media.
    #{SOCIAL_MEDIA} the link/value of the social media.
    Sub-title: "&6Paste your twitter link in the chat:"
    Updated: "&aYour twitter link has been updated!"
    #You can use {SOCIAL_MEDIA} too in case this is not a clickable text because is not a link.
    Message: "&6&l        > Click here to visit {TARGET}'s Twitter! <"
    #This message will be sent after the main message. It just contains 2 placeholders.
    # {PLAYER} replaced by player that clicks the social and {TARGET} replaced by social media owner.
    Additional:
    - "&cThis page of YourNetwork Forums is not affiliated or controlled with us, we cannot"
    - "&cwarranty it's appropriate. Open this link under your own risk."
```
## Placeholders
Available placeholders for PlaceholdersAPI.
### %bettersocial_developer%
Returns plugin developer.\
**Example:** AlonsoAliaga
### %bettersocial_version%
Returns plugin version.\
**Example:** 0.1-BETA
### %bettersocial_value_IDENTIFIER%
Returns the value for that social media. If not linked, returns default value from config.\
**Example:** %bettersocial_value_twitter% => https://twitter.com/YourName => None
### %bettersocial_status_IDENTIFIER%
Returns values from config if linked or not.\
**Example:** %bettersocial_status_twitter% => &aLinked => &cNot linked
### %bettersocial_check_IDENTIFIER%
Returns true or false if the player has the social linked or not.\
**Example:** %bettersocial_check_twitter% => true => false
### %bettersocial_linked_amount%
Returns amount of linked social media of player.\
**Example:** 0 (If none)
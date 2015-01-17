# GTWplayerblips
Modification to the default player blips resource, this will check for team colors, hide the blips between some teams and only show player blips of players within the radar area distance of 180 units, (available to local chat).

## Functions available

`updateBlipColor(player thePlayer)`  
_(server) Called by timer, check so the color of a blip is the same as the team color._

`destroyBlipsAttachedTo(player thePlayer)`  
_(server) Destroys any attached blip element to a player._

`hasPlayerBlip(player thePlayer)`  
_(server) Returns true if the input player has a blip, otherwise false._

## Exported functions

None, _This resource doesn't have any exported functions._

## Requirements

None, _This resource is independent and will run without requirements of other resources._

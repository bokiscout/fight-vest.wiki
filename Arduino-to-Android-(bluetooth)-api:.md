# Arduino to Android (bluetooth) api:
Arduno sed messages in this format:
`[<player>_<strength>]`

### Where:
* `<player> = 1 or 2`
    * 1 = blue fighter
    * 2 = red fighter

* `<strength> = 1 or 2`
    * 1 = medium punch
    * 2 = strong punch

### Example:
`[1_1]` = blue fighter, medium punch

`[1_2]` = blue fighter, strong punch

`[2_1]` = red fighter, medium punch

`[2_2]` = red fighter, strong punch
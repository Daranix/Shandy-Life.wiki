#### PlayerInfo

PlayerInfo is a array associated using the name of the player, PlayerInfo stored in the game information that exists in the database to be used easily.

You must be assigned default values ​​in the onPlayerCreated function , otherwise to try to change the variable simply give error because the value would not be defined.

_Here's a example:_

```javascript
    PlayerInfo[player.name] = {
    id: 0,
    adminlvl: 0,
    faction: 0,
    factionrank: 0,
    phone: 0,
    licenses: {
      car: false,
      boat: false,
      truck: false,
      pilot_helicopter: false,
      pilot_plane: false
    },
  };
```

Then you can change settings easily like this:

```javascript
 PlayerInfo[player.name].adminlvl = 4;
```

More information about how to add more PlayerInfo properties here: [Adding properties to PlayerInfo](NoLink)
#### pLogged

Changes depending if player is logged in or not

```javascript
// Default
 pLogged[player.name] = false;
```

#### pInCall
 Used for phone system to check if the player is in a call/is calling someone

#### pInCallNumber
 Used for phone system to storage what number is calling/number is talking the player

#### ConfirmReg
 Used in /register command to check if need to confirm the register password

#### ConfirmPwd
 Used in /register command to check which password to be confirmed

#### Registered

 Used for checking if the player is registered or not

#### FactionName
 
 Associate faction ID to a Name

#### LicenseName

 Associate license id to a name
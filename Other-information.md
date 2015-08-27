#### Adding new properties to PlayerInfo

First to add a new property we need to assign a default value to do this we go to: onPlayerCreated event (events.js > Utility.onPlayerCreated) and you will find something like this:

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

name of my property is going to be `someProperty`:

```javascript

 PlayerInfo[player.name] = {
    id: 0,
    adminlvl: 0,
    faction: 0,
    factionrank: 0,
    phone: 0,
    someProperty: 0, // HELLO!
    licenses: {
      car: false,
      boat: false,
      truck: false,
      pilot_helicopter: false,
      pilot_plane: false
    },
  };

```

After to change a value you can use the following

```javascript

PlayerInfo[player.name].someProperty = 1;

```


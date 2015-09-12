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

#### Creating shops

To create a new shop just go to gm.utility.LoadShops and add a new item with the following information:

``` javascript 

Utility.LoadShops = () => {
	
	console.log("Loading shops...");
	let shop, position, items; // THIS MUST BE DEFINED

	// 1 - My new shop
	items = ["apple", "orange", "kebab", "cocacola", "bannana", "rat", "lemon juice"]; // Items on the shop MUST BE IN inventory.js and must be a ARRAY
	position = new Vector3f(3360.19, -4849.67, 111.8); // Position of the SHOP
	shop = new Utility.Shop(position, items); // Put the info here
	shop.create(); // Create the shop

        console.log("Loaded " + g_shops + " shop(s)");
}

```

#### Explanations regarding group system.

####### What is the logic of group system?

Well in the group system there are 2 types of identifiers one is the ID of the group in the database and will call another index that is the number that identifies the group in the array.

These two values do not have to be the same, since for example imagine we have 10 groups and the number 5 is deleted in the database between 4 and 6 will be a vacuum group and load all the groups on the server if we wished the group ID and the index of the array should we charge 10 groups exist but only 9 groups

This probocaria that long-term operations to add new members or simply load all the groups on the server lastest more than they should because there would be gaps in the array unused.

PlayerInfo[player.name].groupid contains the ID of the group in the database.

You can get the index of the array of the group where is the player using the function `gm.rpsys.findById(PlayerInfo[player.name].groupid);`

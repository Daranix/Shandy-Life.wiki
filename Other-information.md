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
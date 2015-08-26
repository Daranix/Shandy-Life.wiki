#### gm.utility.proximityMessage(radi, sender, message, opt_color)

Sends a message to all players around another player (sender)

```javascript

commands.set("say", (player,args) {
 let text = args.join(" ");
 gm.utility.proximityMessage(50.0, player, text, new RGB(255,255,255));
});

```


***


#### gm.utility.adminMessage(message, opt_color)

Send a message to all connected administrators

```javascript

commands.set("a", (player, args) {
 let text = args.join(" ");

 gm.utility.adminMessage(text, new RGB(255,255,255));
});

```

***

#### gm.utility.factionMessage(faction, message, opt_color)

Send a message to all players connected with faction id = (faction)

```javascript

commands.set("f", (player, args) {
 let text = args.join(" ");

 gm.utility.factionMessage(1, text, new RGB(255,255,255));
});

```

***

#### gm.utility.PlayerToPoint(radi, player, x, y, z)

Checks if a player is in range of a point

```javascript
commands.set("inrange", (player) {

 if(gm.utility.PlayerToPoint(10.0, player, 3360.19, -4849.67, 111.8)) {
  player.SendChatMessage("Yes! you are in range"); // True
 } else {
  player.SendChatMessage("You are not in range"); // False
 }

});
```

***

#### gm.utility.print(message)

Send a message to console (console.log) with ( date-month-year || hour:minute:seconds )

***

#### gm.utility.isInArray(value, array)

Check if a value is in array

```javascript

commands.set("checkarray", (player) {
 let datArray = [0, 7, 8];

 if(gm.utility.isInArray(7, datArray)) {
  player.SendChatMessage("Yes it's"); // TRUE
 } else {
  player.SendChatMessage("Nope"); // FALSE
 }
});

```

***


#### gm.utility.GetPlayerMoney(player, money)


#### gm.utility.SetPlayerMoney(player, money)


#### gm.utility.GivePlayerMoney(player, money)
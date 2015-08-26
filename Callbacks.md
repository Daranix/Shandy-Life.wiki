**gm.events.onPlayerLogin(player)**

**gm.events.onPlayerUpdate(player, callback, showInfo)**

Event called when info of a player is updated

Params:
 - player
 - callback: See the example for more information
 - showInfo (Default: true)

```javascript

commands.set("promoteadmin", (player, args) => {
  
  if(PlayerInfo[player.name].adminlvl < 3) {
    return player.SendChatMessage("You don't have access to that command");
  }

  if (args.length === 0) {
    return player.SendChatMessage("USAGE: /promoteadmin [id or name] [adminlvl]", red);
  }

  let adminlvl = parseInt(args[1]);

  if(isNaN(adminlvl)) {
    player.SendChatMessage("Admin Level must be a number")
  }

  let targets = gm.utility.getPlayer(args[0], false);

  if (targets.length === 0) {
    return player.SendChatMessage("Unknown Target.", red);
  }
  else if (targets.length > 1) {
    let msg = "found multiple targets: ";
    for (let p of targets) {
      msg += p.name + ", ";
    }
    msg = msg.slice(0, msg.length - 2);
    return player.SendChatMessage(msg, red);
  }

  if(!pLogged[targets[0].name]) {
    return player.SendChatMessage("This user was not logged");
  }

  PlayerInfo[targets[0].name].adminlvl = adminlvl;

  gm.events.onPlayerUpdate(targets[0], function(result) {
    if(result) {
      player.SendChatMessage("[ADMIN] You promoted " + targets[0].name + " to admin level: " + adminlvl);
      targets[0].SendChatMessage("[ADMIN] You was promoted to admin level " + adminlvl + " by " + player.name);
    } else {
     player.SendChatMessage("[ERROR] An error ocurred when trying to upload player info of " + targets[0].name); 
    }
  });

});

```

**gm.events.updateAllPlayers()**

Called when the server updates the info of all players

You can change server update players interval on `main.js`
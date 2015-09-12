# Welcome to the Shandy-Life wiki!

## [Functions](https://github.com/Daranix/Shandy-Life/wiki/Functions)

- [gm.utility.proximityMessage(radi, sender, message, opt_color)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityproximitymessageradi-sender-message-opt_color)
- [gm.utility.adminMessage(message, opt_color)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityadminmessagemessage-opt_color)
- [gm.utility.factionMessage(faction, message, opt_color)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityfactionmessagefaction-message-opt_color)
- [gm.utility.PlayerToPoint(radi, player, x, y, z)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityplayertopointradi-player-x-y-z)
- [gm.utility.print(message)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityprintmessage)
- [gm.utility.isInArray(value, array)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityisinarrayvalue-array)
- [gm.utility.GetPlayerMoney(player, money)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygetplayermoneyplayer-money)
- [gm.utility.SetPlayerMoney(player, money)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitysetplayermoneyplayer-money)
- [gm.utility.GivePlayerMoney(player, money)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygiveplayermoneyplayer-money)
- [gm.utility.groupMessage(gid, message, opt_color)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupmessagegid-message-opt_color)

### [Group functions](https://github.com/Daranix/Shandy-Life/wiki/Functions#group-functions)

- [gm.rpsys.Group.create(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupcreate)
- [gm.rpsys.Group.Update(indexGroup)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupupdateindexgroup)
- [gm.rpsys.Group.addmember(player, gid)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupaddmemberplayer-gid)
- [gm.rpsys.Group.removemember(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupremovememberplayer)
- [gm.rpsys.Group.findById(id)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupfindbyidid)
- [gm.rpsys.Group.LoadGroups(dbconnection)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityloadgroupsdbconnection)

### [Item functions](https://github.com/Daranix/Shandy-Life/wiki/Functions#items-functions)

- [gm.rpsys.Item.findByName(target, name)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemfindbynametarget-name)
- [gm.rpsys.Item.give(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemgiveplayer)
- [gm.rpsys.Item.remove(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemremoveplayer)

### [Shop functions](https://github.com/Daranix/Shandy-Life/wiki/Functions#shop-functions)

- [gm.rpsys.Shop.create()](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityshopcreate)
- [gm.rpsys.Shop.buy(player, item, quantity)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityshopbuyplayer-item-quantity)
- [gm.rpsys.Shop.sell(player, item, quantity)]()
- [gm.rpsys.LoadShops()](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityloadshops)

## [Callbacks](https://github.com/Daranix/Shandy-Life/wiki/Callbacks)

- [gm.events.onPlayerLogin(player)](https://github.com/Daranix/Shandy-Life/wiki/Callbacks#gmeventsonplayerloginplayer)
- [gm.events.onPlayerUpdate(player, callback, showInfo)](https://github.com/Daranix/Shandy-Life/wiki/Callbacks#gmeventsonplayerupdateplayer-callback-showinfo)
- [gm.events.updateAllPlayers()](https://github.com/Daranix/Shandy-Life/wiki/Callbacks#gmeventsupdateallplayers)

## [Global Variables](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables)

- [PlayerInfo](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#playerinfo)
- [pLogged](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#plogged)
- [pInCall](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#pincall)
- [pInCallNumber](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#pincallnumber)
- [ConfirmReg](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#confirmreg)
- [ConfirmPwd](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#confirmpwd)
- [RegisterPwd](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#registered)
- [FactionName](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#factionname)
- [LicenseName](https://github.com/Daranix/Shandy-Life/wiki/Global-Variables#licensename)
- [ShopInfo]()
- [GroupInfo]()
- [FarmPoint]()

## Other information

- [Adding new properties to PlayerInfo](https://github.com/Daranix/Shandy-Life/wiki/Other-information#adding-new-properties-to-playerinfo)
- [Creating shops](https://github.com/Daranix/Shandy-Life/wiki/Other-information#creating-shops)
- [Explanations regarding the group system](https://github.com/Daranix/Shandy-Life/wiki/Other-information#explanations-regarding-group-system)

## List of functions/callbacks/variables and other information order by version

#### 0.6

- [gm.rpsys.Shop.sell(player, item, quantity)]()

#### 0.5

- [gm.rpsys.Group.create(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupcreate)
- [gm.rpsys.Group.Update(indexGroup)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupupdateindexgroup)
- [gm.rpsys.Group.addmember(player, gid)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupaddmemberplayer-gid)
- [gm.rpsys.Group.removemember(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupremovememberplayer)
- [gm.rpsys.Group.findById(id)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupfindbyidid)
- [gm.rpsys.Group.LoadGroups(dbconnection)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityloadgroupsdbconnection)
- [gm.rpsys.groupMessage(gid, message, opt_color)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilitygroupmessagegid-message-opt_color)
- [gm.rpsys.Shop.create()](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityshopcreate)
- [gm.rpsys.Shop.buy(player, item, quantity)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityshopbuyplayer-item-quantity)
- [gm.rpsys.LoadShops()](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityloadshops)
- [gm.rpsys.Item.findByName(target, name)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemfindbynametarget-name)
- [gm.rpsys.Item.give(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemgiveplayer)
- [gm.rpsys.Item.remove(player)](https://github.com/Daranix/Shandy-Life/wiki/Functions#gmutilityitemremoveplayer)
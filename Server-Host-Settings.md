Here are the available options for dedicated server owners. If you'd like to setup your own dedicated server, check out the FacePunch wikipedia page on [dedicated servers](https://wiki.facepunch.com/sbox/Dedicated_Server).

## Maps

Server owners can select which maps they want in their mapvote by creating a `maps.txt` file in the `data/matt/ttt/maps.txt` path found within s&box. The file itself should contain a map indent on every single line.

`maps.txt`
```
facepunch.construct
facepunch.flatgrass
```

## Bans

Admins can ban people via the `ttt_ban <steam_id> <minutes_ban_length> <reason>` command. These bans will be stored in `data/matt/ttt/bans.json` after the server closes.
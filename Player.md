in this section we will cover some basic stuff about how to handle some player configurations.

## The Native way

lets cover some Native methods that will help us with configure the player.

a way to get reference to player:

`int player = CONVERT_INT_TO_PLAYERINDEX(GET_PLAYER_ID());`
`GET_PLAYER_ID()` return uint 




## Objects to reference the players and the other peds

`IVPed` is the class that contain all the required functions to handel a ped

in order to get a pointer for the player we write the following code:

`IVPed playerPedNEW = IVPed.FromUIntPtr(IVPlayerInfo.FindThePlayerPed());`

`SetHealth(float health, int unk)`

`float health` -  value between 100 to 200. set the ped health.

`int unk` - unclear yet

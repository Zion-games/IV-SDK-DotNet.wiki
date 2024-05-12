in this section we will cover some basic stuff about how to handle some player configurations.

## The Native way

lets cover some Native methods that will help us with configure the player.

a way to get reference to playerID:

`int player = CONVERT_INT_TO_PLAYERINDEX(GET_PLAYER_ID());`
`GET_PLAYER_ID()` return uint 

`GET_PLAYER_CHAR(int playerID,int out playerPed)` function used to retrieve the character model for a given player. It takes two parameters:

`playerID`: The index of the player.
`out playerPed`: A variable where the player character model will be stored.
This function does not return a value, but instead assigns the player character model to the out playerPed variable.

```
int playerPed;
GET_PLAYER_CHAR(playerID, out playerPed);
// Now playerPed contains the model of the player character
```

#### cloths

to change clouth we need the model reference (we got it with `GET_PLAYER_CHAR`)

SET_CHAR_COMPONENT_VARIATION(int playerPed, uint component, uint model, uint textuer);

component - the body part/ component 


| Index | Component |
|-------|-----------|
| 0     | Head      |
| 1     | Torso     |
| 2     | Legs      |
| 3     | Suse      |
| 4     | Hands     |
| 5     | Shoes     |
| 7     | Hair      |
| 8     | Sus2      |
| 9     | Teeth     |
| 10    | Face      |


model - the model variation

Texture - the textuer

## Objects to reference the players and the other peds

`IVPed` is the class that contain all the required functions to handel a ped

in order to get a pointer for the player we write the following code:

`IVPed playerPedNEW = IVPed.FromUIntPtr(IVPlayerInfo.FindThePlayerPed());`

it's better to make the playerPedNew as a Global variable and call the pointer in the `Main_Initialized` function.
.
#### Health and Armor

`SetHealth(float health, int unk)`

`float health` -  value between 100 to 200. set the ped health.

`int unk` - unclear yet


#### Teleport

in order to teleport any entity in the world we use `Teleport` function.

The Teleport method is used to change the position of an entity in the game world. 
It has two overloads:
1. `Teleport(Vector3 v, bool bDontUpdatePhysicsMatrix, bool bImmediately)`: 

newPosition (Vector3): This represents the new position in the game world where the entity will be teleported. It's a 3D vector with x, y, and z coordinates.
bDontUpdatePhysicsMatrix (bool): If set to true, the physics matrix (which might control things like collision detection and physics simulations) will not be updated after the teleportation.
bImmediately (bool): If set to true, the teleportation will happen immediately, without any delay or animation. 

2. Teleport(IVMatrix mat, bool bDontUpdatePhysicsMatrix, bool bImmediately): This method is similar to the first one, but instead of a Vector3 position, it takes an IVMatrix argument mat. This matrix might represent not only the position, but also the rotation and scale of the entity. The other two arguments work the same way as in the first method.

example:
```
float x = 0.0f;
float y = 0.0f;
float z = 0.0f;
Vector3 newPosition = new Vector3(x, y, z); // create a new Vector3 with the desired coordinates
playerPedNEW.Teleport(newPosition, false, true); // teleport the player to the new position
```

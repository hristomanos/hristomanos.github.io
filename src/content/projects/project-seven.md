**Role**: Solo Game Developer

**Engine**: Unity

**Duration**: 1 week

**Platforms**: Windows

## Overview
---

Set sail, dodge cannon fire and conquer enemy fortresses in this pirate-themed Unity prototype. Built solo in one week, it features physics-based ship steering, cannon combat, enemy ships, resource pickups and a tilemap island world.

The project was developed as part of a university module, from pitching the concept to building a playable prototype.

![Rookie Level 4](/images/Pirate/finalGameplay.gif "width=100%")
![Game moment 1](/images/Pirate/PirateGameCover2.png "width=100%")
![Game moment 2](/images/Pirate/PirateGameScreenshot1.png "width=100%")

## Development Log
---

### Setting up the tilemap

I kicked off development by generating the world map. I had already downloaded the pirate set from [Kenney](https://kenney.nl/assets) so I imported the tileset and sliced it into individual tiles. Then I used Unity’s tile palette to set up a tileset. Added the individual tiles, and I was ready to paint the tiles into the level. Then I created a Tilemap object that contains the grid used for placing the individual tiles and the tilemap itself that renders the tiles. If the tile assets are too big, this is because each tile in the original tileset is set to 100 pixels per unit. Meaning that 100 pixels within the tileset will correspond to one world unit. This makes each tile look massive. I updated that variable to the proper pixel size for each tile such that it maps perfectly on the grid used for the tilemap. I started laying out the world map, but I noticed that if I would like to have trees and foliage, then I would have to create new tilemaps with a different sorting layer value. So, I sorted the layers in the tilemap as follows:

- Sea level: 0
- Nearshore level: 1
- Ground level: 2
- Foliage and object level: 3

Then I added a tilemap collider to tilemap_ground and tested it with a falling cube:

![Testing tile colliders](/images/Pirate/collisionCheck.png "width=50%")

---

### Setting up the player movement
#### Initial attempts
I started with a script. I knew that I wanted to create a more accurate feel of ship movement rather than a generic game object with an arcade-style movement.

I decided to make a ship that:
- Moves forward on its own.
- Can turn left and right, but instead of right abrupt angle; the turn is rather curved.

Instead of moving the sprite directly, I thought it’d be better to use the  physics component such as a rigid body to get better results in terms of looking believable. I started by setting its velocity but couldn't remember what vector is used to refer to the local one that is in object space.
So I used `Vector2.down` since the ship is looking down. For turning the ship, I tried to find what properties the rigid body exposed to me to utilize. I found `angularVelocity` and `AddTorque()` that had to do with rotation.

The first attempt was this:
![Code of player movement mechanic v1](/images/Pirate/playerMovevementMechanicV1.png "width=80%")
and the result:
![Result in game (V1)](/images/Pirate/firstFunnyAttemptOnPlayerMovement.gif "width=80%")
![Result diagram](/images/Pirate/playerMovementV1Diagram.png "width=80%")

I then fixed the downward movement by remembering that the correct way is to use the local vector `-transform.up` and not the global vector `Vetro2.down`. Important note is that the ship is pointing downwards by default so I used a signed local vector to refer to the local downwards vector. Then I tried to change the angular velocity directly, but it didn’t work as I wanted it to because the controls looked like they were inverted. Left turned it right and vice versa. Also, Unity suggests not changing the angular velocity directly since it might produce unrealistic results, so I tried finding a different approach.

My second attempt:
![Code of player movement mechanic v2](/images/Pirate/PlayerMovementMechanicV2.png "width=80%")
and the result:
![Result in game (V2)](/images/initialSteering.gif "width=80%")

#### The Fix

I eventually fixed the steering by placing a hypothetical "motor" and applying a rotational force to it rather than on the ship itself. I created a new child object - which is empty with just a transform - and placed it at the back of the ship. 

![Player motor](/images/Pirate/playerMotor.png "width=50%")
![Player prefab](/images/Pirate/playerPrefab.png "width=50%")

Then I used that position as reference in my script where I could apply either a left or right force vectors depending on player input.

![Code of player movement mechanic v3](/images/Pirate/PlayerMovementMechanicV3.png "width=100%")

This approach worked as intended but still the ship felt slow and heavy and continued to turn even though I had released the button. Increasing the angular drag decreased the amount of turning after button release. I was happy with the current feeling and controls.

![Result in game after fix](/images/Pirate/fixedSteering.gif "width=100%")

The ship was moving around the map but was getting out frame. I added a cinemachine camera that follows the player around.

While playtesting, I noticed that there was an issue where Unity didn't place the tiles on the maps pixel-perfect and they were flickering since there were 1px gaps on the edge of each sea tile. I managed to fix it by importing each tile separately instead of using the Tilemap.

I also thought to add a white trail that fades out to add the visual effect of water foam coming after the ship.

Then I was ready to set sail!
![Player movement](/images/Pirate/finalPlayerMovementMechanic.gif "width=100%")

---

### Shooting mechanic
The shooting mechanic is quite basic and not very optimised but does the job as intented. The way it works is as follows: We instantiate a cannon ball with each player input - in this case the player presses the space button. Then we update the linear velocity of each cannon balls' rigid body at each frame. We multiply its front vector transform with a set speed.

![Cannon ball](/images/Pirate/cannonBallRigidBody.png "width=100%")
![Shooting Mechanic](/images/Pirate/shootingMechanic.png "width=100%")

I then added white trails after each cannon ball to give that cartoonish feel and make them more apparent.

![Rookie Level 4](/images/Pirate/shootingMechanic.gif "width=100%")

#### What I would add next
I wanted to add a smoke visual effect with each cannon shot to hide the spawnning of cannonballs.

To optimise it, I would implement an object pool for the cannon balls.

---

### Enemies
There are two types of enemies: the **enemy forts** the player is trying to capture and the **enemy ships** protecting them.

#### Enemy Forts
I built the forts using the tilemap and placed cannons around them to create fixed lanes. Each fort fires volleys at intervals, so the player has to find a route through its defences while lining up their own shots.

Forts have health and award points when captured. Once a fort's health is depleted, its flag changes to the pirate flag, giving the player visual feedback that they have conquered it.

#### Enemy Ships

I also created enemy ships to add a threat that responds to the player. Stationary ships rotate to face the player and fire towards them. This creates a different challenge from the forts' fixed firing lanes.

When a ship is destroyed, it awards points and drops health and ammunition pickups. This rewards the player for engaging enemies while helping them stay supplied for the next encounter.

To reuse functionality, I created a shared enemy base class for health, scoring values and cannon spawn points, then added separate behaviours for forts and ships.

![Enemy Capture](/images/Pirate/finalGameplay.gif "width=100%")

### Power-ups
I added a power up to represent a different player state and to give a temporary advantage to the player.

![Speed power up](/images/Pirate/speedPowerUp.png "width=40%")
# Player Rockets
If the particle system used for the player's rockets have a User Parameter named "ExplosionRadius", that parameter's value will be set to that of the attack's damage radius upon the explosion spawning. An example of this implementation can be found in the "NS_PlayerRocketExplosion" particle system. Nothing should break if this value is omitted from the particle system, though the particle will have to way of changing with the explosion's radius.

Don't forget to actually link a value in the particle system (such as the particle's size) to the ExplosionRadius parameter!
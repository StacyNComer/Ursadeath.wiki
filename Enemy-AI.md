# Enemy Animations

All enemy animation blueprints should be derived from the **UDEnemyAnimInstance** class. This class simply keeps the blueprint updated on the enemy's state. Here are the values derived enemy blueprints have. Note that all of these values update automatically:

**EnemyDead** - True if the enemy has been killed.

**EnemyStunned** - True if the enemy is stunned.

## Death Animations

Enemy death animations must have the notify **"UDEnemyDeathNotify"** added to the end of their timeline if to make the enemy ragdoll instead of just freezing.

# Enemy AI

There is currently an example melee enemy (The yellow cylinder) placed in the arena. It has a simple behavior tree that causes it to follow the player (but not attack).

* All enemy AI Controllers are derived from the **UDEnemyController** class, which is made to have child classes made from it using blueprints. This class has an **EnemyBehavior** variable: Whatever Behavior Tree this variable is set to will be ran when the game starts.

* If the Behavior Tree's Blackboard has a value named "Player", it will be set to be the player's Actor. **BB_EnemyBase** should already be set up like this, so I recommend you make any new Blackboards a child of this.

* Enemies themselves have an "Attack" event that you can define behavior for in Blueprints. The enemy AI does not currently call this event.
# Enemy Blueprints

## Important Events

**On Spawn Sequence End** - As long as the **Spawn Instantly** value isn't set to true, enemies have a brief delay before they are given their AI. This delay, known as **"Spawning In"**, is represented by them having a glowing yellow texture and remaining in their default pose. After an enemy finishes **Spawning** and has been given their AI, the OnSpawnSequenceEnd event is called. This event is especially useful if a Blackboard value needs to be set when an enemy spawns.

**On Interrupted** - Currently called whenever the enemy is stunned or dies. When either of these occur, an enemy's AI is paused and they cancel any current movement. However, any behavior not controlled by the enemy's **Movement Component** or **Behavior Tree** (like, for instance, an ongoing attack controlled by the enemy blueprint or their animations) might still continue even though the enemy is stunned or dead! This event is useful for ending such behaviors.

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
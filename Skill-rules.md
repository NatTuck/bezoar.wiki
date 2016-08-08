Skills generally apply some effects to some targets.

Example: The "stab" skill applies a damage effect to an enemy.

 * A target is any Champ in the current battle.
 * An effect does something to a Champ. This can either be immediate or it can last for several turns.

Evaluation of skills works as follows:
 * For each effect:
   * Select a target.
  * For each effect, add that effect to the target.
  * For each champ, apply any effects.

Skills have:
 * Effect name, args: (e.g. ["dmg", 3], ["stun", 2])
 * Target team: (one of "ally", "enemy", "any")
 * Range: (0 - 4); 0 is self, 4 is anyone
 * Pick: (one of: "self", "hurt", "healthy", "random")
 * Targs: (0 - 8) Number of targets to pick.


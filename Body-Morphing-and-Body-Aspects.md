The goal of body morphing, programming wise, is to have a second class and respective instantiated object to describe the player's creature's physical makeup as it changes throughout the adventure. It is planned that stats will have a direct influence on creature physicality. Various body conditions, such as injuries or slenderness, will have a lesser or temporary impact on stats while also affecting creature appearance.

When not affecting gameplay and skills, the second class and instantiated object will utilize a database of description vocabulary in order to paint a picture of the character with words. The goal is to produce a clear idea to the player that their creature and its journey are dynamic, and that more than just discovered items and kills can stay with your character. All in all, it is proposed that body morphing will make up a significant portion of coding.
For example:

### Initial Cyclops description with lower STR/END/AGL
`...hanging by the **average** sides of the Cyclope's **average** **untoned** frame are two **hairy** **untoned** arms, ended by large, **soft**, and **hairy** hands. **One scar** **runs** down the **forearm**, **darker** than the rest of the surrounding **skin**`.

Each word surrounded by asterisks represents a descriptor generated after considering creature race, stats, and body aspects. Here are some body aspects that will change with player actions:

### Muscularity
Bulk of your creature, and represents the portion of weight that's muscle. Higher strength levels lead to larger bulk. Will increase size of shoulders, arms, chest, legs, midsection. Affects your character's intimidation aspect.

### Tone
Definition of muscle on your creature. Inversely proportionate to body fat. Affects your character's intimidation aspect, and size of arms, chest, legs. Increases as agility and endurance grow in levels. Proposed bonus if both AGL and END get maxed, extra definitions as creature would be in peak physical condition.

### Body Fat
Also contributes to the bulk of your creature, and represents the portion of weight that's fat. Inversely proportionate to tone. Excessively high levels of body fat incur negatives on endurance and agility. Body fat increases size of shoulders, arms, chest, legs, midsection. Affects your character's indimidation aspect.

### Scars
Primarily affects the intimidation aspect. Depending upon severity of wound and location of body, may become weak point of your character (attack bonus against creature). Fresh scars may also apply negatives to stats.

### Natural Weapons
Claws, teeth, and horns play a role in the intimidation aspect, outside of combat. They can grow huge, or get broken.

### Intimidation Aspect
Overall measure of how "scary" your creature is. The higher, the less enemies and other entities would want to approach you. Would draw the attention of tougher foes. The lower, the more common enemies and other entities feel comfortable with taking a chance against your creature. Tough foes mostly wouldn't see the point in engaging your creature. Hypothetically, with innovation and some creative thought, no actual changes to the body can change this aspect, and can help your creature get in or out of situations.

Other body morphs and aspects may be introduced, and ones listed here may be tweaked.
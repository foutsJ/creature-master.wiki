The goal of body morphing, programming wise, is to have a second class and respective instantiated object to describe the player's creature's physical makeup as it changes throughout the adventure. It is planned that stats will have a direct influence on creature physicality. Various body conditions, such as injuries or slenderness, will have a lesser or temporary impact on stats while also affecting creature appearance.

When not affecting gameplay and skills, the second class and instantiated object will utilize a database of description vocabulary in order to paint a picture of the character with words. The goal is to produce a clear idea to the player that their creature and its journey are dynamic, and that more than just discovered items and kills can stay with your character. All in all, it is proposed that body morphing will make up a significant portion of coding.
For example:

### Initial Cyclops description with lower STR/END/AGL
`...hanging by the **average** sides of the Cyclope's **average** **untoned** frame are two **hairy** **untoned** arms, ended by large, **soft**, and **hairy** hands. **One scar** **runs** down the **forearm**, **darker** than the rest of the surrounding **skin**`.

Each bolded word represents a descriptor generated after considering creature race, stats, and body aspects. Here are some body aspects that will change with player actions:

### Muscularity
Bulk of your creature, and representative of muscle portion of weight. Higher strength levels lead to larger bulk. Will increase size of arms, chest, legs, and only minorly affect tone.
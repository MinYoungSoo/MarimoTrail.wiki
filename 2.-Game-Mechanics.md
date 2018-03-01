# Player Mechanics

 
### Movement
**Horizontal Movement:**
- Keys used: A (Left), D (Right).
- Progressive velocity.
- Speed changes with the player's size; the smaller the size, the faster it goes.

**Vertical Movement (Water Gravity):**
- Automatic (while you're not in the ground).
- Constant value.
- Speed changes with the player's size; the smaller the size, the less fast it falls.

**Squash / Dash / Attack:**
- Key used: Click (mouse)
- It's a type of impulse that forms through releasing the water inside the Marimo. 
- The direction is given by the position of the mouse when the player clicks. 
- Has a delay. 
- Can attack/destroy: sea snail, goldfish, rocks(*). 
- Colliding with a floor, a roof or a wall stops the impulse. 

### Gameplay
**Life:**
- Is measured with units. From 0 to 100. 
- Player starts with a max of 60 life points. 
- The player's life can be see in it's size (better explained down) and in the UI. 
- When the marimo is hurt, some of the marimo's filaments get unattached and start floating in the water. Marimo decreases in size. 
- The player can move the marimo to the filaments to get back half of the life he has lost. When the player recovers life, the marimo's size increases. 
- The player can also find free-floating filaments that give more life than the one from it's own body. 

**Size:**
- Size is constantly related to the player's life. Less life, less size. 
- 5 Levels of size. 20 Life points each. 
- When the marimo is smaller, his velocity increases but it's attack decreases. 
- When the marimo is bigger, his velocity decreases but it's attack increases. 
- Some of the levels use a particular player size, like small tunnels that force you to lose life to go through them.(*) 

### Enemy Mechanics
**Sea Snail:**
- Has an horizontal patrol. 
- Doesn't react when seeing the player. 
- Can be destroyed. 
- Damage given: 20 life points. 
- Attacks needed to be destroyed: 1. 

**Jellyfish:**
- Has a vertical patrol. 
- Doesn't react when seeing the player. 
- Damage given: 30 life points. 
- Indestructible. 

**Goldfish:** 
- Is static until he sees the player, then starts chasing the player to eat him. 
- When he damages the player, and the player's filaments detach, he tries to move to them to eat them.
- Damage given: 30 life points. 
- Attacks needed to be destroyed: 2.

### Environment Hazard Mechanics
**Urchin:**
- Static. 
- Damage given: 10 life points. 
- Indestructible. 

**Tide:**
- Uses time counter to activate/deactivate. 
- Forces the player to move into it's direction. When inside the tide, the player's movement aren't available. 
- Doesn't do any damage. 

**Toxic Algae:**
- Static. 
- Damage given: 20 life points. 
- Indestructible. 

**Sea Garbage: (*)**
- It moves horizontally and vertically in a small area. 
- Damage given: 10 life points. 
- Attacks needed to be destroyed: 1. 

**Rock: (*)**
- Static. 
- Blocks the player's path. 
- Attacks needed to be destroyed: 1. 
- Doesn't do any damage. 

### Conditions of Victory and Defeat
- Victory: go through all levels until you reach the top of the sea. 
- Defeat: Lose all life points and die. 

### Items and Power-ups
**Player filaments:**
- They detach from the player and float static, until they disappear(*). 
- Life given: 5-15 life points. 

**Free-floating filaments:**
- Static. 
- Can be encountered through the level. 
- Don't disappear. 
- Life given: 20 life points. 
- Has the same size as the player's filament but it's in a different colour(*). 

**Special filament:**
- Static. 
- Can be encountered through the level two times. 
- They give life points but also increase the player's max life points. 
- Life given: 40 life points. 
- Player's max points: +20 life points. 

**Rainbow filament: (*)**
- Static. 
- Can be encountered through the level but are protected by hazards. 
- They restore the player's health to it's max. 
- Once the player gets the power-up, it goes into a rainbow state. While in this state the player doesn't get any damage and can destroy any enemy just by touching it (attack is not necessary to kill it). 
- Power-up time: 10 seconds. 

### Level Design
- To be implemented

### Flow Map
- To be implemented 

(*) This sign means it's an optional idea in the game, that can be not implemented. 
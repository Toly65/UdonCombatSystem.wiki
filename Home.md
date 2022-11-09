# index
## Components
* playerHealthManager
* Bullet
* explosive
## Systems
* Guns
* Hitboxes
* Matchmakers
* Damage Standard(how to make things compatible with TUCS)




## Setup

### video tutorial
<a href="http://www.youtube.com/watch?feature=player_embedded&v=lrTGZMADlvo&t
" target="_blank"><img src="http://img.youtube.com/vi/lrTGZMADlvo&t/0.jpg" 
alt="Tutorial Video" width="240" height="180" border="10" /></a>

Relies on [Udon Stow System](https://github.com/Toly65/Udon-Stow-System)
### Combat System Setup
1. Setup a new project using the [Creator Companion](https://vrchat.com/home/download) 
2. Drag the combat system prefab into the scene
3. Find the playerHealthManager gameobject
4. Assign a spawn point into the spawn points array

### Gun setup
1. Use one of the gun prefabs as a template
2. Place anything visual on the rotation point
3. Have the script as the first parent of the pickup
4. Configure variables as desired

#### For projectile weapons
1. Perform the above steps in Gun Setup
2. Have a gameobject with a collider and a bullet script
3. Assign variables there
4. Assign this bullet prefab to the gun
5. Untick raycast damage
6. Ensure that the projectile is slow as unity's collision will not play nice at actual bullet speeds

Projectile weapons should contain any scripted things they are firing out within themselves in a disabled form in order to clone them for use in game, this allows them to be preconfigured. An example of something you would want to clone would be a physical bullet
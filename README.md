# Final-Project
Project OverView: This project was a very rich and enlightening experience for me being I always wanted to create my own game, however, little did I know the complexities behind every action inside of a simple game. Quest for Earth is a text-based adventure game written in Java. The player explores a fantasy version of Earth made up of linked areas where they are able to fights enemies in each area, finaly, attempting to defeat the Frost Dragon, restoring the world.

# How To Run
Import Project into an existing workspace, open the file and run Game.Java

# Classes & Roles
### Attackable (interface)	
    Holds implemented methods attack() and takeDamage(int) for combat and fights
### Character (superclass)	
    Name and health shared by enemies and players / implements Attackable
### Player (extends Character)	
    The user, holds a Weapon, the current Room, and attacks with the weapon's damage
### Enemy (extends Character)	
    An enemy name, a description, and boolean if the enemy is the boss
### Weapon	
    Holds the player's weapon, and the weapons damage
### Room	
    Stores generated rooms with positions of current room and its four exits; Also shows enemies, whether the room is locked and whether it has a campfire
### Game
    Builds the world, runs the main loop, handles commands, combat, and saving/loading

# Features
### Exploration: 
move between six connected rooms with go <direction> (north, south, east, west)
### Combat: 
turn-based fights with attack or flee
### Locked areas: 
Atlantis Ruins opens after the Mummy is defeated, and the Fortress opens after the Yeti is defeated
### Resting: 
rest fully heals the player, but only at the campfire in the Amazon Rainforest
### Scouting: 
scout's recursive method counts the enemies in every room connected to the current one
### Save and load: 
save and load store the player's name, health, location, and defeated enemies in savegame.txt
### Status: 
status shows the player's health and weapon

# Challenge History:
A big challenge I faced completting this project was putting my foot in the door. I had so many ideas on what I wanted create but my ambitions fell short with my innexperience. To streamline my process I looked toward a guide, terminus, which is an educational text-based interface game used to teach begginers on linux / bash and bin. Using this, I started drafted the game, beggining with the gameplay loop and identifying missing peices I needed to solve in order to give the game life. From there I faced many more problems involving debugging, errors and inconsistent variables, but in the end I was able to pull through and make my goal a reality. 

# DeBug History:
Two bugs that took a lot of attempts to resolve came from: 
### Save/Load System & locked areas
During my first attempt I laid out what I wanted inside my save file: The players name, health and last room. At first my goal was to call the toString methods and split the string data into a long string, however after researching, I found it far easier to print out the get method data directly into the file. With this I was able to proceed in test runs through the game. When testing I found whenever my character was loaded into a locked room, specifically the fortress, they would become stuck. The problem was the save file did not have a option to state these areas were unlocked so whenever I tried to leave the fotress into the Chilling peaks which were locked, I would get a locked area message. To work around this I implemented a defeatedEnemies ArrayList which changed a large portion of my code. What this field provides is a collection of defeated enemies and inside the gameplay loop the system checks whether any of the required enemies needed to unlock the locked rooms were defeated. Implementing this into the code removed the locked area obstacles when trying to traverse through a newly loaded saved file. This bug taught me that one discovered issue has the ability to effect all files and methods.
### Connecting Rooms
The difficulty in connecting my areas was apparent. What I first attempted in doing was writing a 'connected' room object parameter inside the room object but I kept getting does not exist errors because when calling the following room the object was yet to be created. Solving this I gave every room an asigned number (1,2,3..) and tracked what rooms were connected to which using if else statements. eg. : If location == 1 && player wanted to go east / location = 2. Using this I was able to succesfully traverse through the game using that format. The problem I found with this  was it eventually turned into a sloppy mess. With every room I wanted to add, there would be 4 directional variable if/else statements I had to implement. One, if there was a connected area to the north, two/three, If there was a connected area to either side (east or west), and finaly, if the player wanted to go back to a previosly explored area. Provided this and also the fact that checks were required against the room to tell if it was locked using an if/esle statement; I decided organizing a method call to link the rooms would be beneficial. Now when the game is started, the connected method is called after each individual room objected is created, to accuretly connect the rooms with eachother. 

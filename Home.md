# App-05 Game: Surviving Jeffrey



## Description:

 

The code is a simple game developed using the Pygame library. The game features a character controlled by the player, two UFOs, and beams that the player needs to avoid. The objective is to survive as long as possible while avoiding the beams.
 

At the start of the game, the Pygame window is initialized with a specified width and height. The images for the background, character, UFO, and beam are loaded and scaled to appropriate sizes.
 

The initial positions of the character and the UFOs are set. The character is positioned at the bottom of the screen, and the UFOs are positioned at the top.
 

The game loop begins, where events are continuously processed. The player can control the character by using the left and right arrow keys. The character's movement is limited within the boundaries of the screen.
 

The character can also jump by pressing the spacebar or the up arrow key. The character will move upward and then fall back down. The jumping motion is simulated using a jump count and a gravity-like effect.
 

The UFOs move horizontally towards the character. One UFO moves directly towards the character, while the other UFO moves horizontally from left to right and reappears from the left side of the screen once it reaches the right side.
Beams are periodically generated from the UFOs and move downwards. The player must avoid these beams by manoeuvring the character. If the character collides with a beam, the player loses life.
 

The score increases whenever the player successfully avoids a beam. The number of hits (collisions) with beams is also tracked.
 

A life bar is displayed at the top-right corner of the screen to indicate the player's remaining life. The life bar decreases as the player gets hit by beams.
 

The game continues until the player's life reaches zero. At that point, a "Game Over" message is displayed in the middle of the screen.
 

The game loop runs at 60 frames per second to ensure smooth gameplay. The Pygame window is updated and the clock is ticked accordingly.
 

Overall, the code implements a basic game where the player controls a character to avoid beams from UFOs, survive as long as possible, and achieve a high score.
 






## Eight features of the game described:

1. Character Control: The player can control the character using the left and right arrow keys to move horizontally and the spacebar or up arrow key to jump.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/8e6887d5-5c33-4ff8-a492-33bb4812ca32)

2. UFO Movement: Two UFOs are present in the game. One UFO moves directly towards the character, while the other UFO moves horizontally from left to right and reappears from the left side of the screen. 

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/22c7bef1-30fe-4486-a357-698bf8690565)


3. Beam Generation: Beams are periodically generated from the UFOs and move downward. The player needs to avoid these beams to prevent losing life.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/ef1448cd-67fc-4a6d-afcd-e2c6cb016ac4)
  

4. Scoring System: The game keeps track of the player's score, which increases whenever the player successfully avoids a beam.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/59ea6964-a08c-4fcd-8af8-3b6e2cfc39f9)

 
5. Hit Counter: The number of hits (collisions) with beams is recorded. This counter increases when the character collides with a beam.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/596b31b4-f5a3-41b6-a93d-745ef44004bb)


6. Life Bar: A life bar is displayed at the top-right corner of the screen, indicating the player's remaining life. The bar decreases as the player gets hit by beams.
  
![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/14cebb95-beed-4e82-af30-615bb532df4a)

7. Game Over Condition: The game ends when the player's life reaches zero. At that point, a "Game Over" message is displayed in the middle of the screen.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/08c85017-344d-4b75-8e58-60e6c29946f3)
 

8. Graphics and Sound: The game features graphical elements such as background image, character image, UFO images, and beam images. Background music is also played during gameplay.

![image](https://github.com/cimem37/APP05_Videogame/assets/76502749/223c8231-6baa-4032-947c-bc76726c28bc)

## Evaluation :

Extension : Enhanced Visual Effects: Adding visual effects, such as particle effects or animations, can enhance the overall visual appeal of the game. For example, when the character jumps or collects power-ups, visual effects can be used to make those actions more visually engaging.

Improvement : Power-ups and Bonuses: Introducing power-ups or bonus items can add excitement and variety to the gameplay. These power-ups could provide temporary advantages, such as invincibility or increased speed, or offer additional points when collected. They can be placed strategically throughout the game to encourage exploration and reward skilled play.
 

Extension : Difficulty Levels: Implementing different difficulty levels can cater to players with varying skill levels. By gradually increasing the speed of the beams, UFO movements, or adding more challenging obstacles, players can choose the level that suits their abilities and enjoy a more personalized gaming experience.

Improvement : Additional Levels or Game Modes: Expanding the game with multiple levels or different game modes can offer more variety and longevity. Each level can introduce new challenges, environments, or mechanics, keeping the gameplay fresh and engaging. Additionally, alternative game modes, such as time trials or endless modes, can provide different objectives and test the player's skills in unique ways.

Limitation : Missing High Scores and Leader boards: Incorporating a high score system and online leader boards can introduce a competitive element to the game. Players can strive to achieve higher scores and compare their performance with other players globally. This can add replay value and motivate players to improve their skills( as of no multiplayer yet developed )

Limitation : Lifebar  tends to be limited to 10 hits ( as 10% each ) limiting the hits to maximum 10 ( hard for first timers ) 
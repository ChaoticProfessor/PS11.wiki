PS11 Log.


Added Debris Class to Participants. - JAY

Added placeDebris() Method to Controller - JAY

Modified ShipDestroyed() Method to use placeDebris()- JAY

Modified asteroidDestoyed() Method to asteroidDestroyed(Asteroid) method and made it so that debris is created upon destruction always, and if the asteroid creates two smaller asteroids upon destruction if it is not small - JAY

changed controller class to make controls functional - Parker

changed Bullet() to make semi-functional bullets - Parker

added getLives(), getScore(), and getLevel() methods to controller - JAY

Modified AsteroidDestroyed() Method to add scores according to rubric scalars for asteroid points- JAY

Modified initialScreen() Method to set the initial level to 1 and the initial score to 0- JAY

Modified placeDebris() Method to be public - JAY

Modified shipDestroyed() Method to generate debris - JAY

Modified keyPressed () to limit numBullets to at most 8 at one time - Parker

Modified Bullet() to subtract 1 from numBullets when a bullet disappears - Parker

Modified initialScreen() to make numBullets be 0 when a new game is started - Parker

changed Bullet() to make bullets shoot in the correct direction - Parker

Modified Screen.Java to display the lives in the top left corner, and the score/level in the top right - John

Modified Debris class, so that debris actually spawns where it should by making the poly.move to go to (0,0)

Modified Screen.Java by using controller.getLives() instead of controller.lives, and initialized lifeOutLine
 -Parker

Modified Bullet.Java to have them disappear after the correct amount of time -Parker

Modified Controller.Java to make the lives of the ship 3, to make the ship re-spawn , and to fix the randomization of asteroid creation after a larger one has been destroyed

Made the basics for Alien class and made a placeAlien method(), the alien movement is sadly not perfected yet- JAY

Modified Ship class to show fire- JAY

Fixed issue with placeDebris for ship and alien classes -Parker

Modified controller, bullet, and alien so that aliens respawn once they've been hit - Parker

created AlienBullet class -Parker

Made Aliens shoot correctly, made smaller alien faster than regular one -Parker


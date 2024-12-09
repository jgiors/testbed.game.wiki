Intro
=====

This is the design document for my testbed.game project. The testbed is a very simple, single-screen, old-school, space shooter, but the game type may change in the future, depending upon my needs. The game is not intended to be complete or polished.

Features Summary
================

* Single-screen with wrap-around.
* Avatar is a simple space ship (currently a filled circle).
* Positional controls: Arrows or WASD keys, screen-absolute (not relative to ship "heading").
* Firing controls: Mouse-controlled cursor.
* Waves of enemy objects which randomly "teleport in" and attack the avatar.
  * The teleport in should take a short period of time and indicate where the enemy will appear so the player has some time to move the avatar out of the way.
* JSON tuning file.

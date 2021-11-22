## Initialization

The game menù is initializated in the following 2 cases:
* Every time the user starts the Game application, just after the small video intro;
* Whenever the user quits an ongoing gameplay.

Regarding the last point, the user can quit the gameplay and go back to the main menù or exit the game.


### Screen Fade-In

The menù is initializated with a 1s screen Fade-In effect.


### Background

Below the 800x600 Menu Background:

![background](./.img/Menu_Background.jpg)

### String Frame

The menu strings frame shall be positioned in the middle of the page. Below the framework dimentions:

![background](./.img/Main_menu.jpg)

### String Font and Sizes

Below the Menu string details:
* Font: Bauhaus 93;
* Color: White;
* Size: 48.

See the example below (pay attenction to the first menù voice is in hovering state):

![menuvoices](./.img/Menu_Voices.jpg)

### Hovering State

The "hovering" state of the menu items consists in resizing the hovered menù voice to 72pt. Below the possible cases:
* The user flies over the item with the mouse without selecting it;
* The user scrolls with the up and down arrows between the menu items (each selected item passes to the Hovering status);

![hovering](./.img/Menu_Hover_Voice.jpg)

#### Default Hovering State

By default, every time the menu is displayed (after initializing the game or after exiting the gameplay), the first item, "New Game" is displayed in Hovering state.

### Click State - Fade Out

Whenever an item in the main menu is selected (via keyboard or mouse click), a screen fade-out lasting 1 second always follows. This condition is independent of what will be shown later when choosing the voice.

### Music

Background menu music shall be something related to Maze and Forest.


## Menu Voices

This Chapter contains all the menu voices, each paraghraph details the actions. Below the ordered list:
* New Game
* Load Game
* Options
* Exit


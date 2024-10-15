This page provides an overview of the `Game.Interaction` class, which is responsible for interacting with the player in the mini-game. It contains methods to send messages, request input, and handle player actions. Below is the detailed explanation of the two main functions: `notifyPlayer()` and `getPlayerResponse()`.

***

### `notifyPlayer(self, t, content)`
This function sends messages to the player. It formats the output with a header and displays either plain text or a list-based message.

#### Syntax:

`notifyPlayer(self, t, content)`

#### Parameters:

* **`t` (str):** Specifies the type of content. Possible values:
  * `"text"` – To print a simple message.
  * `"list"` – To print a predefined list of responses (if implemented in `self.dict_responses`).
* **`content` (str or list):** The content to display, either as a string or a list key.

#### Behavior:

The first printed line:  
`!-----`  
The second printed line displays the given content.

#### Example:
``````````````
gameInteraction = Interaction()

# Notify the player with a text message
gameInteraction.notifyPlayer("text", "You found a sword!")

# Notify the player with a list response (assuming dict_responses is defined)
gameInteraction.notifyPlayer("list", "food_options")
``````````````
Output:
``````````````
!-----
You found a sword!
``````````````

### `getPlayerResponse(content)`
This function prompts the player for input, displaying the provided content as a question. It captures the player's response and returns it.

#### Syntax:

`getPlayerResponse(content)`

#### Parameters:

* **`content` (str):** The question or prompt to show the player.

#### Behavior:

Prints the prompt followed by:  
`?-----`  
Waits for the player to input their response.  
Returns the player's input as a string.

#### Example:
``````````````
gameInteraction = Interaction()

# Ask the player to choose an action
action = gameInteraction.getPlayerResponse("What do you want to do?")
``````````````
Output:
``````````````
What do you want to do? >
``````````````

***

### Usage in the Game Logic
Below is a short example of how these two functions are used in the game logic:
``````````````
class Interaction(Game):
    def __init__(self):
        Game.__init__(self)

    @staticmethod
    def request_action():
        action_id = gameInteraction.getPlayerResponse("""What do you wanna do?
"w" to walk
"e" to eat
"s" to stop the game
""")

        if action_id.lower() == "w":
            player.walk()
        elif action_id.lower() == "e":
            player.eat()
        elif action_id.lower() == "s":
            Game.stop()


#Example execution
gameInteraction = Interaction()
gameInteraction.request_action()
``````````````
This example asks the player to perform an action and calls corresponding methods based on the input.

***

### Summary
`notifyPlayer()` sends formatted messages to the player, either as text or list-based responses.  
`getPlayerResponse()` prompts the player for input and returns the response.  
These functions simplify player interactions by handling input/output operations and integrating them with game mechanics.
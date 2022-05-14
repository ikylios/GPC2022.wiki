# On testing

The game does not currently contain any unit tests. Testing has been done at runtime. 

A more detailed testing of the game’s most important functionalities (in a user story -kind of format) is done before the final delivery, details and results below.

## Delivery test

### Start menu:
- Player can start game <span style="color:green">*yes*</span>
- Player can quit game

### Core game loop:
- Player can play for 2 days before game ends
- 2-5 customers are generated each day
- Player can pause game
    - Player can continue game
    - Player can quit game

### Customers:
- First customer arrives automatically
- Player can seat customer with home key
- Customer orders a meal chosen from the customer type’s specific order list
    - A ghost orders a Spydäri (hash) or a Ranskikset (fries)
- Player can interact with customer to see what they order
- Player can serve meal to customer
    - Customer rejects incorrect meal
    - Customer accepts correct meal
- Customer leaves after eating

### Kitchen & cooking:
- Player can choose an ingredient from the ingredient menu (using keyboard)
- Player can prepare meals:
    - Spydäri (hash)
    - Fries
    - Bread
    - English breakfast
    - Cucumber salad
    - Tomato salad
    - Basic burger
    - Deluxe burger

### Restaurant space:
- Player cannot go outside restaurant space
- Player cannot climb on walls
- Player does not get stuck anywhere

## Logging

Logging is done with a simple print method. Logs can be viewed in the Godot console. Below is an example of log messages generated during one in-game day:

```
Day begins
Generated amount of customers: 4
Tried to offer meal: Cucumber_Salad. Customer wants: Bread
Tried to offer meal: Cucumber_Salad. Customer wants: Basic_Burger
Not a fryable ingredient: dough
Not a fryable ingredient: Basic_Burger
Can't invite in more customers; all customers have been served for the day!
Can't combine: Cut_Tomato, Lettuce
Day ends. Days remaining: 1
```
# Main scene: Restaurant, Food index

![image](https://user-images.githubusercontent.com/43032726/167306725-3dc89ff7-a9d2-4557-a78e-bb413d26bbe9.png)

## Restaurant
The `Restaurant` scene is where most of the game logic handling is done. A list of customers for the day is kept in an array, and the number of customers that are yet to be served is tracked in `customers_to_serve`. The restaurant scene utilises a state manager through Godot's `group`s. 

#### Begin day
The `Main` calls `Restaurant` to begin a new day with `start_day()`. 2-6 customers are generated from a list of customer types - for now, the list contains a ghost type customer only. After this, `enter_restaurant()` is called. A customer is `pop`ped from the array, added to the group "entering_customers" and made to enter through the front door. 

#### Customer arrival
Each time a customer has finished a path, a signal `done_moving` is fired and received by `_on_finished_moving()`. This method checks whether any free seats are available: seats are either in group "free_seats" or "taken_seats". If there are free seats, seat_customer() is called, and the customer is moved to group "new_customers". If there are no free seats, the customer stays put and waits for a free seat.

#### Customer seating
The method `seat_customer()` pops the first free seat in "free_seats" and the first customer in "new_customers" and moves the customer to the position of the free seat. Lastly, the customer is moved to "customers" and the seat is moved to "taken_seats".

#### Serving a customer
A customer that is in the group "customers" waits patiently for the player to prepare their order. Order management is done between the player and the customer (see Interactable objects). 

### Customer departure
When a customer `leave()`s, `leaving_seat_in_point(customer, point)` of the Restaurant scene is called. The seat that is being freed is moved back to the group "free_seats", the customer is moved to the `Exit_door`, the customer count is updated and finally, `customer_arrival()` is called. `update_customer_count()` subtracts 1 from the current count. If the amount of `customers_to_serve` is 0, the day has ended. An `end_day` signal is emitted.

#### End day
The `end_day` signal is received by the function `_on_Restaurant_end_day()`. The method subtracts from the days that are remaining, and launches a fading animation handled by `Transition_screen`. If there are still playable days, `begin_day()` is called. Here, an animation is played, and `start_day()` in the Restaurant scene is called. Note that `Main` calls `begin_day()` at its initiation (= `_ready()`).

## Food index
Used to check all food related logic. Contains all possible meals, work-in-progress meals and ingredients. This data is saved in an external [.json file]((https://github.com/ikylios/GPC2022/blob/main/src/assets/foods.json)). Each entry contains info on 
* **name:** food name
* **path:** path to sprite image
* food properties: **cuttable**? **friable**? **bakeable**? if so, has the name of the handled ingredient
* **ingredients**: if the food is a meal, that is, it contains multiple ingredients, what ingredients the food consists of

# Interactable objects: furniture, customers

![image](https://user-images.githubusercontent.com/43032726/167306799-74723cd3-30d9-4b9a-9a40-92e1f44b9d9c.png)

All objects that the player needs to interact with extend `Interactable`. This scene+script package serves as a makeshift interface, as GDscript doesn't directly support interfaces. Interactable contains an `Area2D` called Interaction Area, and receiver methods that react to the player entering and exiting the Interaction Area. The method `interact()` is overwritten according to object functionality.

## Player
Notable here is the state system to handle movement animation. The method `_physics_process(delta)` listens for keyboard input from WASD keys. This input is translated to a direction in `input_to_direction(x, y)`: up, down, left or right. The current state of the player is also updated in this function. If the player is moving and holding an object, the state is `CARRY`. If the player is not moving and holding an object, the state is `IDLE_CARRY`. The same logic is applied when the player is not carrying an item, making the two possible states `IDLE` and `WALK`. Depending on the state and the recent direction of movement, a name can be formatted to fetch the correct animation to be used for the player character. The most recent direction is stored in the variable `prev_movement`. Slight changes to the carried item's position is done using direction in `update_item_sprite_position()`.

## Furniture
* `Counter`s are the only place where ingredients can be mixed together, creating work-in-progress meals or meals.
* `Frying pan` utilises a timer. After setting a friable ingredient on the frying pan, the timer starts. The progression of this timer is visualised with a progress bar over the stove. The fried ingredient is transformed into the fried version of the ingredient after the timer runs out.
* `Frying pan` and `Oven` work nearly identically, oven being slower than the frying pan.
* If a customer is in group "customers" and enters `Exit_door`'s `Area2D`, the door forces the customer to delete itself using `queue_free()`
* `Stool`s add themselves to the group "free_seats" at initialisation
* `Cutting board`'s `interact()` is used only to chop ingredients

## Customer
For now, only a ghost type customer is implemented. At initialisation, an `order` is randomly selected from an `order_list` of all possible orders for the customer type. Once a customer enters the establishment, they can be `interact()`ed with, revealing their order to the player using an image of the dish in the `Order_bubble`. If a customer is `waiting_on_meal()` (= is in group "customers"), and the player offers a meal, the customer checks whether the offered dish was the same as the original order. If the meal is not what the customer wants, the customer reacts negatively using the `Order_bubble`, and the customer will not receive the meal. If the meal is the same as the order, the customer takes the dish and starts to `eat()`. After a moment, the customer finishes the meal and begins to `leave()`. They let the Restaurant know they are `leaving_seat_in_point()`, which includes the position of the seat they occupied.

# The rest: utilities, UI

![image](https://user-images.githubusercontent.com/43032726/167306826-38e2950c-1d28-4e3d-b51d-ee7c6511ef97.png)

## Pathing
To make the customers able to move, a pathing system was implemented. When a customer needs to move, 
1. `Navigation2D` generates a path from the customer’s location to the goal location
2. This array of points is made into a curve that is utilised by a `Walkable_path` that is created at runtime
3. A `RemoteTransform2D` (child node of `Walkable_path_offset`) is assigned a customer that is to be moved
4. The `RemoteTransform2D` updates the customer’s position according to the `Walkable_path`'s curve
5. After the customer is moved to the goal position, the `Walkable_path` deletes itself

![image](https://user-images.githubusercontent.com/43032726/167316210-bcd7dea0-94af-4a21-8d9a-9fb9dfa9f9cd.png)

This implementation keeps the tree clean and makes it possible to create multiple paths easily. See more [here](https://github.com/ikylios/GPC2022/issues/6).


![Vigiglant Robot (2)](https://github.com/tsoneriu1/vigilant-robot/assets/138617362/72d9b98c-7d8b-4960-9666-092e035de409)



Simulates a coffee ordering system.



#### Global Variables

stopwords - A list of words that indicate the user wants to stop interacting with the bot (e.g., "stop", "bye").

okwords - A list of words that indicate the user wants to continue (e.g., "yes", "sure").

soup - Reference to "No soup for you" from a Seinfeld episode. If a user doesn't order anything or give bad input too many times the program exits.

#### Function Definitions:

##### coffee_bot - 
This is the main function that runs the coffee ordering process.
It welcomes the user and initializes an empty list drinks to store their orders.

It enters a loop that continues as long as the user wants to order another drink (order_drink == 'y').
Inside the loop, it calls **get_size** and **get_drink_type** to get the user's choices.

It formats the order and adds it to the drinks list.

It asks the user if they want another drink and validates the input using a loop.

It displays the user's order as a list.

It prompts for the user's name and thanks them for their order.

##### get_drink_type - 
This function asks the user for their drink type and validates the input.

It offers three options: brewed coffee, mocha, and latte.

If the user chooses "latte", it calls **order_latte** to potentially offer a special flavor.

For invalid input, it calls print_message (generic error message) and asks again.

order_latte (partially defined) - This function is supposed to handle ordering a latte, potentially offering a limited-edition flavor.


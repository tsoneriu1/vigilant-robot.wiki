Start -> Welcome message

-> Order loop (repeats until user stops)
-> Size selection (call get_size function)
-> Drink type selection (call get_drink_type function)
-> Brewed coffee (confirmed)
-> Mocha (confirmed)
-> Latte
-> Peppermint mocha (offered via order_latte)
-> Yes (confirmed as peppermint mocha)
-> No (confirmed as regular mocha)
-> Invalid choice (error message, loop back to drink type selection)
-> Add drink to order list
-> Continue loop (user chooses yes/no)
-> Yes (loop back to size selection)
-> No (exit loop)

-> Order confirmation (list all drinks in order)

-> Name request (user enters name)

-> Thank you message (thanks user and mentions order readiness)

```
graph LR;
A[Welcome to the cafe!] --> B{Would you like to order another drink? (y/n)};
B --> C{Stop interacting [stopwords]};
B --> D{Yes [okwords]};
D --> E[Get size];
E --> F{Get drink type};
F --> G{Brewed coffee} | a;
F --> H{Mocha} | b;
F --> I{Latte} | c;
I --> J{Peppermint mocha [special offer]} | a ;
I --> J{Mocha} | b;
J --> B;
G --> B;
H --> B;
C --> |bye| End;
```
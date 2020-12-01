# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram ![Class Diagram](https://drive.google.com/file/d/1DyOAMlHrJZhheyidU3VoeBpTGElGGOfe/view?usp=sharing)
     
## Testing

Program.main();
******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> printall

====================
Cyrn's Stock List
====================

101: Xp Pen Artist 12 Pro stock level: 0
102: Samsung Galaxy S7 Edge stock level: 0
103: Razer Blade 15 stock level: 0
104: Asus Rog Strix G15 stock level: 0
105: Xiaomi Redmi 9A stock level: 0
106: Wacom Cintiq Pro 16 stock level: 0
107: Wacom Cintiq Pro 24 stock level: 0
108: Wacom Cintiq Pro 32 stock level: 0
109: Wacom Intuos Pro stock level: 0
110: Lg G7 ThinQ stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> add

Adding a new product
Enter the product name
> Razer Blade 15
Enter a product ID
> 103

New Product added 103: Razer Blade 15 stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> add

Adding a new product
Enter the product name
> Asus Rog Strix G15
Enter a product ID
> 104

New Product added 104: Asus Rog Strix G15 stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> add

Adding a new product
Enter the product name
> Samsung Galaxy S7 Edge
Enter a product ID
> 102

New Product added 102: Samsung Galaxy S7 Edge stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> add

Adding a new product
Enter the product name
> Wacom Cintiq Pro 24
Enter a product ID
> 107

New Product added 107: Wacom Cintiq Pro 24 stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> add

Adding a new product
Enter the product name
> Lg G7 ThinQ
Enter a product ID
> 110

New Product added 110: Lg G7 ThinQ stock level: 0

******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program
> remove
A product has been removed
******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> restock
Delivered 10 Xp Pen Artist 12 Pro
Delivered 10 Samsung Galaxy S7 Edge
Delivered 10 Razer Blade 15
Delivered 10 Asus Rog Strix G15
Delivered 10 Xiaomi Redmi 9A
Delivered 10 Wacom Cintiq Pro 16
Delivered 10 Wacom Cintiq Pro 24
Delivered 10 Wacom Cintiq Pro 32
Delivered 10 Wacom Intuos Pro
Delivered 10 Lg G7 ThinQ
Delivered 10 Razer Blade 15
Delivered 10 Asus Rog Strix G15
Delivered 10 Samsung Galaxy S7 Edge
Delivered 10 Wacom Cintiq Pro 24
Delivered 10 Lg G7 ThinQ
******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> search

Searching Product
Enter the product name
> Samsung Galaxy S7 Edge
******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> sell
******************************
 Stock Management Application 
    App05: Marta Cyrn
******************************

    Add:        Add a new product
    Remove:     Remove an old product
    Search:     Finds a product
    Restock:    Restocks products
    PrintAll:   Print all products
    Sell:       Sells the product
    Quit:       Quit the program

> quit

[Testing1](https://github.com/BNU-Comp-Marta/BlueJ-PartA/blob/master/app05-stock/Testing.txt)
[Testing2](https://github.com/BNU-Comp-Marta/BlueJ-PartA/blob/master/app05-stock/Testing2.txt)
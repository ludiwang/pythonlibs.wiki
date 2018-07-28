# Menu class: a simple menu system 

## Introduction

The Menu class helps you to build a simple command line menu system quickly. This is not a graphical menu system.
The purpose is to make it easy for you to run certain system commands or self defined functions in a easy way.

## Example of how to use it
Suppose you have four self defined functions that you want to call via a menu system, and you want to be able to navigate up and down in the menu. This example shows how to implement it with this menu class.

### Step 1: Import the class
from menu import Menu

### Step 2: Define the functions you want to call

def cmd1a():

    print("1a")

def cmd2a():

    print("2a")

def cmd1b():

    print("1b")

def cmd2b():

    print("2b") 

### Step 3: Create the menu object with the level 0 main menu.
Create a menu object called menu1 and create the first menu item at the same time.

The constructor accepts a list that containts 4 members:
* Menu name: this is a unique identifier
* Menu title: this is shown on the top of the menu
* A integer: this is the level of the menu item, the first is 0
* A list that containts strings with the structure: {menu item name}:{menu item command}:{type of command} 

In following example, the first menu called 'main' is created, which has title "Main menu", it has level 0 and
has three menu options, all three translate to menu commands.

`menu1 = Menu(["main","Main menu",0, `

              ["menu sub 1:sub1:menu",

               "menu sub 2:sub2:menu",

               "exit:exit:menu"]])

### Step 4: Add more menu entries:

Following codes add two sub menu entries to allowing running the four functioned defined above. User can also use 'up' command to go a level up in the menu.

`menu1.add_menu_entry(["sub1","Sub menu 1",1,`

                    ["run cmd1a:cmd1a():cmd",
                 
                     "run cmd1b:cmd1b():cmd",
                 
                    "up:up:menu",
     
                    "exit:exit:menu"]])

`menu1.add_menu_entry(["sub2","Sub menu 2",1,`

                    ["run cmd2a:cmd2a():cmd", 
                 
                    "run cmd2b:cmd2b():cmd",
  
                    "up:up:menu",
 
                    "exit:exit:menu"]])

### Step 6: Start menu

Now it's time to show the menu, when the user made a choice, run the command correspond to the choice, and run the menu again.

`menu1.show_menu()`

`while True:`

    exec(menu1.get_choice())

    menu1.show_menu()

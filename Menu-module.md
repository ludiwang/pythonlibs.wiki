# Menu class: a simple menu system 

Example of how to use: suppose you have four self defined functions that you want to call via a menu system, and you want to be able to navigate up and down in the menu. This example shows how to implement it with this menu class.

Step 1: Import the class
from menu import Menu

Step 2: Define the functions you want to call
def cmd1a():
    print("1a")
def cmd2a():
    print("2a")
def cmd1b():
    print("1b")
def cmd2b():
    print("2b")

Step 3: Think how you want to menu layout to look like. This menu class offer three ways of navigation: via menu items, go back(level up) and exit. The menu is created top down, first level 0, then level 1 etc. In this example we create a two level menu system.

Step 4: Create the menu object with the level 0 main menu.
menu1 = Menu(["main","Main menu",0,
              ["menu sub 1:sub1:menu",
               "menu sub 2:sub2:menu",
               "exit:exit:menu"]])

Step 5: Add more menu entries:
menu1.addMenuEntry(["sub1","Sub menu 1",1,
                    ["show a:cmd1a():cmd","show b:cmd1b():cmd","up:up:menu","exit:exit:menu"]])
menu1.addMenuEntry(["sub2","Sub menu 2",1,
                    ["show 2a:cmd2a():cmd", "show 2b:cmd2b():cmd","up:up:menu","exit:exit:menu"]])

Step 6: Start menu
menu1.showMenu()
while True:
    exec(menu1.getChoice())
    menu1.showMenu()

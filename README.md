# Game Inventory Management System

A console-based RPG inventory manager written in Java. It models a small game
world where characters carry items, with support for creating items, managing
each character's inventory, and trading items between characters.

## What it does

A text menu drives the program:

1. View all available items
2. View all characters
3. Create a new item at runtime
4. Add an item to a character's inventory
5. Remove an item from a character's inventory
6. Trade an item from one character to another
7. Exit

The world is seeded with sample items (swords, shields, bows, armor) and
characters, each with their own inventory and a maximum carrying capacity.

## Design

The project is built around four classes, each with a clear responsibility:

| Class | Responsibility |
|-------|----------------|
| `Item` | Item data: name, type, rarity, value, weight (encapsulated with getters/setters) |
| `Character` | A character with a name, level, carrying capacity, and an inventory of items; adds, removes, and totals item weight |
| `GameWorld` | Holds all items and characters; handles creation, lookup, and trading logic |
| `GameManager` | Entry point; seeds the world and runs the interactive menu loop |

## Concepts demonstrated

- Object-oriented design (encapsulation, single-responsibility classes)
- Collections (`ArrayList`) for dynamic item and character lists
- Case-insensitive search by name across items and characters
- Console input handling and menu-driven control flow with `Scanner`

## Running it

Compile and run from the `src` directory:

```bash
javac src/*.java -d out
java -cp out GameManager
```

Coursework project, Valencia College (Computer Programming and Analysis).

# The Minesweeper game

> Estimated time to be completed: x hours

From [Wikipedia](https://en.wikipedia.org/wiki/Minesweeper_(video_game)), Minesweeper is a single-player puzzle video game. The objective of the game is to clear a rectangular board containing hidden "mines" without detonating any of them, with help from clues about the number of neighboring mines in each field. The game originates from the 1960s.

In this project we will learn about recursion while developing a minesweeper game. The game will be developed in three parts and those parts are available as branchs in this github repository for you to download.

Also, this project assumes you know the basics around the Greenfoot software. If you don't, please check the previous lessons [here](https://github.com/iptp/greenfoot).

### Part 1 - Exploring the world

To start, download the part 1 of the project from [here](https://github.com/iptp/minesweeper/tree/Part1). This is the basic project to start our minesweeper game. Inside it you will find two classes. Let's break them down.

###### Minesweeper class

```java
public class Minesweeper extends World {
    public static final int WIDTH = 10;
    public static final int HEIGHT = 10;
    public static final int CELLSIZE = 30;

    private int fieldSize;
    private int bombs;
    private boolean firstPlay;

    private Block[][] field;

    public Minesweeper() {
        super(WIDTH, HEIGHT, CELLSIZE, false);

        firstPlay = true;
        fieldSize = 10;
        bombs = 10;

        field = new Block[fieldSize][fieldSize];

        for(int i = 0; i < fieldSize; i++) {
            for(int j = 0; j < fieldSize; j++) {
                field[i][j] = new Block(i, j);
                addObject(field[i][j], i, j);
            }
        }
    }

    public int getFieldSize() {
        return fieldSize;
    }

    public boolean isFirstPlay() {
        return firstPlay;
    }
}
```

This is the main World class of our game. It holds the constant values for **width**, **height** and **cellsize** to be used when constructing our world, the variables for the **fieldSize**, the number of **bombs** and if it is the **firstPlay** from the player.
It also instantiate the field matrix and add new Block objects to the game.

###### Block class

```java
public class Block extends Actor
{
    private Minesweeper game;
    private GreenfootImage blockImage;
    private GreenfootImage bombImage;
    private boolean bomb;
    private int number;
    private int i, j;

    public Block(int i, int j) {
        blockImage = new GreenfootImage("Block.png");
        bombImage = new GreenfootImage("Bomb.png");

        bomb = false;
        number = 0;

        this.i = i;
        this.j = j;
        setImage(blockImage);
    }

    @Override
    protected void addedToWorld(World game) {
        this.game = (Minesweeper) game;
    }

    public void setAsBomb() {
        this.bomb = true;
    }

    public void removeBomb() {
        this.bomb = false;
    }

    public boolean isBomb() {
        return this.bomb;
    }

    public void setBombImage() {
        setImage(bombImage);
    }
}
```

The is the class that represents each Block in our field of 10x10. Each Block has a `number` associated with itself to represent the number of `bombs` around it, a position `i,j` in the field and `GreenfootImage` variables to hold the images for the block and the bomb.

Each Block also has a `game` variable that holds an instance to the Minesweeper class as soon as the Block is added to the world. This will be needed later.

###### Inside the Greenfoot

If you run the project in the Greenfoot Software you will get the following:

![Minesweeper Part1 Image 1](https://github.com/iptp/minesweeper/blob/Part1/images/minesweeper-part1-image1.png)

Since the world is already made for us, it's time to start thinking about the next steps. The following is a pseudo-code on what needs to be done in order to complete a simple minesweeper game.

1. Build the world
2. Build the blocks
3. Put the blocks into the world
4. Loop while hasn't won game
    * Check the click from the user
    * If it's the first play
        1. Sort the bombs
        2. Update the numbers
    * If is a bomb, lost the game.
    * If not a bomb, turn the block to display the number.
    * Check if the user has won the game.

As you can see above, one of the rules in the minesweeper game is that the user can never click on a bomb in the first play. Because of that, the bombs and the numbers in each cell can only be sorted and updated after the user has done the first play. This part will stay for Part 2 of our project.

Let's know focus on preparing the loop and checking if the user is clicking in any of the blocks.

##### Exercise
Try to add code in the `act` method from the Block class that checks for the user's mouse click. After that, use the `game` variable to display the i and j of the Block that has been clicked by using the `drawText` method.

<details>
    <summary>Click to see a possible implementation</summary>

    act method in Block class:
    ```java
    public void act() {
       if(Greenfoot.mouseClicked(this)) {
           int mouse = Greenfoot.getMouseInfo().getButton();
           // 1 is left button
           if(mouse == 1) {
               // convert i and j to strings
               String ipos = String.valueOf(this.i);
               String jpos = String.valueOf(this.j);
               // draw text in the middle of the screen
               game.drawText(ipos + "," + jpos, game.getWidth()/2, game.getHeight()/2);
           }
       }
   }
   ```

</details>

<!--
Question example
<details>
  <summary>Q1: What is the best Language in the World? </summary>
   A1: JavaScript
</details>
-->

<h1 align="center">The Minesweeper game</h1>

> Estimated time to be completed: x hours

From [Wikipedia](https://en.wikipedia.org/wiki/Minesweeper_(video_game)), Minesweeper is a single-player puzzle video game. The objective of the game is to clear a rectangular board containing hidden "mines" without detonating any of them, with help from clues about the number of neighboring mines in each field. The game originates from the 1960s.

In this project we will learn about recursion while developing a minesweeper game. The game will be developed in five parts and those parts are available as *branchs* in this github repository for you to download.

Also, this project assumes you know the basics around the Greenfoot software. If you don't, please check the previous lessons [here](https://github.com/iptp/greenfoot).


<h2 align="center">Part 1 - Exploring the world</h2>

To start, download the part 1 of the project from [here](https://github.com/iptp/minesweeper/tree/Part1). This is the basic project to start our minesweeper game. Inside it you will find two classes. Let's break them down.

##### Minesweeper class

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

##### Block class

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

##### Inside the Greenfoot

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

As you can see above, one of the rules in the minesweeper game is that the user can never click on a bomb in the first play. Therefore, the bombs and the numbers in each cell can only be sorted and updated after the user has done the first play. This part will stay for Part 2 of our project.

Let's know focus on preparing the loop and checking if the user is clicking in any of the blocks.

##### Exercise 1
Try to add code in the `act` method in the Block class that checks for the user's mouse click. After that, use the `game` variable to display the i and j of the Block that has been clicked by using the `drawText` method.

[Click to see a possible solution](https://gist.github.com/tibuurcio/03f94e600969546ff770#Exercise-1)


<h2 align="center">Part 2 - Sorting the bombs</h2>

The [Part 2](https://github.com/iptp/minesweeper/tree/Part2) code has an implementation from the exercise above.

In this part we are going to handle the user click to see if is the first play and sort the bombs in the field.

To start, we don't need the code to show the position i,j from the block, so we can start by leaving our act method from the Block class as following:

```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            //check if its first play
        }
    }
}
```

##### Exercise 2
If we check the `Minesweeper` class we can see there's a `isFirstPlay` method there, as well as a `endFirstPlay` method. We can use both methods with the variable `game` to check and handle if the user is performing his first play in the game. Try to create code that shows text on screen when it's the first play and also when it's not. Remember to change the value of the `firstPlay` variable with the `endFirstPlay` method.

[Click to see a possible solution](https://gist.github.com/tibuurcio/03f94e600969546ff770#Exercise-2)

After knowing it's the first play the user does, we need to sort the bombs into the field. There are a few ways of sorting positions for a matrix, the way we are going to do is using two int vectors to represent the positions i and j inside the field.

In order to let our code organized we should create separated methods for each task, and since it's a task that will only be executed once we can use the  `Minesweeper` class to do it by using the `game` variable.

```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            if(game.isFirstPlay()) {
                game.sortBombs(i, j);
                game.endFirstPlay();
            } else {
                //to do...
            }
        }
    }
}
```

Notice how the `sortBombs` method has 2 int parameters, i and j. This is needed in case our algorithm put a bomb in the position where the user has clicked in the first play.

For sorting the bombs, at first we have 2 vectors with integers:

v1|-|-|-|-|-|-|-|-|-|
---|---|---|---|---|---|---|---|---|---
0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9

v2|-|-|-|-|-|-|-|-|-|
---|---|---|---|---|---|---|---|---|---
0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9

Then we will scramble them by looping through each one and randomly swapping their positions, ending up with the following e.g.:

v1|-|-|-|-|-|-|-|-|-|
---|---|---|---|---|---|---|---|---|---
3 | 8 | 5 | 1 | 9 | 0 | 4 | 7 | 6 | 2

v2|-|-|-|-|-|-|-|-|-|
---|---|---|---|---|---|---|---|---|---
8 | 1 | 9 | 0 | 6 | 3 | 5 | 2 | 7 | 4

After that we use each position of v1 as rows and each position of v2 as columns for positioning the bombs in the field.

 - | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
---|---|---|---|---|---|---|---|---|---|---
 0 | - | - | - | X | - | - | - | - | - | -  
 1 | X | - | - | - | - | - | - | - | - | -  
 2 | - | - | - | - | X | - | - | - | - | -  
 3 | - | - | - | - | - | - | - | - | X | -  
 4 | - | - | - | - | - | X | - | - | - | -  
 5 | - | - | - | - | - | - | - | - | - | X  
 6 | - | - | - | - | - | - | - | X | - | -  
 7 | - | - | X | - | - | - | - | - | - | -  
 8 | - | X | - | - | - | - | - | - | - | -  
 9 | - | - | - | - | - | - | X | - | - | -  

 The following method can be used in the `Minesweeper` class:

```java
public void sortBombs(int i, int j) {
    //create and fill the 2 vectors
    int v1[] = new int[bombs];
    int v2[] = new int[bombs];
    for(int k = 0; k < bombs; k++) {
        v1[k] = k;
        v2[k] = k;
    }

    //scramble them using random values for the positions
    for(int k = 0; k < bombs; k++) {
        int r = Greenfoot.getRandomNumber(bombs);
        int aux = v1[r];
        v1[r] = v1[k];
        v1[k] = aux;

        r = Greenfoot.getRandomNumber(bombs);
        aux = v2[r];
        v2[r] = v2[k];
        v2[k] = aux;
    }

    //put bombs in their positions
    for(int k = 0; k < bombs; k++) {
        int x = v1[k];
        int y = v2[k];
        field[x][y].setAsBomb();
    }
}
```

 The last thing we need to do is check wether the position that the player has clicked for his first play has been sorted by our algorithm to be a bomb, and remove it in that case by using the methods available in the Block class. That's where we use the `i and j` variables passed to the method. Since we our method is pretty big already, let's do another method for it.

```java
public void sortBombs(int i, int j) {
    /* previous code */
    checkAndRemoveBomb(i, j);
}
```

##### Exercise 3
Implement the `checkAndRemoveBomb` method in the `Minesweeper` class to check wether the field in the `i,j` position is a bomb and remove it case positive.

[Click to see a possible solution](https://gist.github.com/tibuurcio/03f94e600969546ff770#Exercise-3)

At that point we can't see any change when we click on a block inside the game, but we can use the `printField` method that's in the `Minesweeper` class to print our field into the console and test wether the bombs are being sorted correctly.

![Minesweeper Part 3 Image 1](https://github.com/iptp/minesweeper/blob/Part3/images/minesweeper-part3-image1.jpg)

<h2 align="center">Part 3 - Updating the block's numbers</h2>

The [Part 3](https://github.com/iptp/minesweeper/tree/Part3) code has an implementation from the exercise above.

In this part we are going to update the numbers in each block of the field to display the number of bombs around it when clicked.

As with sorting the bombs, we can use the world class to update the numbers since it's piece of code that's only going to be executed one time. Inside the `act` method from the Block class, we can add the `game.updateNumbers` method:

```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            if(game.isFirstPlay()) {
                game.sortBombs(i, j);
                game.updateNumbers();
                game.endFirstPlay();
            } else {
                //to do...
            }
        }
    }
}
```

Inside the `Minesweeper` class, we can loop through the field looking for bombs and updating it's adjacent numbers. In order to do that, we will need to use the `getNeighbours` method present in the `Actor` class, however, this method has protected access in the Actor class. This means that only Actors and it's children classes can use the method. To start developing the logic, let's create loop through the field in the `updateNumbers` method in the `Minesweeper` class.

```java
public void updateNumbers() {
    for(int i = 0; i < fieldSize; i++) {
        for(int j = 0; j < fieldSize; j++) {
            if(field[i][j].isBomb()) {
                field[i][j].increaseAdjacentNumbers();
            }
        }
    }
}
```

Whenever the `field[i][j]` is a bomb, we will have to call the `increaseAdjacentNumbers` method to increase it's neighbours numbers.

##### Exercise 4
Inside the `Block` class, implement the `increaseAdjacentNumbers` method. Use the `getNeighbours` method to get a `List` of all it's neighbours and increase each one's number by 1. Also note that since the `number` variable is private in the block we need to create another method for incrementing the number. We can name it `increaseNumber`.

[Click to see a possible solution](https://gist.github.com/tibuurcio/03f94e600969546ff770#Exercise-4)

As we can see from the `getNeighbours` documentation:

```java
List<A> getNeighbours(int, boolean, Class<A>)
```

The first parameter is the distance in cells we want to consider as neighbours, the second is if we want to consider diagonal neighbours and the third one is the class type we are looking for.

You can use the `Minesweeper` class `printField` method again for testing the game.

```java
public void updateNumbers() {
    /* previous code */
    printField();
}
```

<h2 align="center">Part 4 - Turning the blocks</h2>

The [Part 4](https://github.com/iptp/minesweeper/tree/Part4) code has an implementation from the exercise above.

In this part we will turn the block after the user has clicked on it and react accordingly. This is the part where the recursion enters in our game since whenever we click in a block that has no bombs around (number 0), we need to keep opening the adjacent blocks until we find a block that has bombs around (number different than 0).

At first, let's update the numbers. To start, we need to turn the block wether it's the first play or not, therefore, let's create the `turn` method in the `act` of the `Block` class.

```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            if(game.isFirstPlay()) {
                game.sortBombs(i, j);
                game.updateNumbers();
                game.endFirstPlay();
            }
            turn();
        }
    }
}
```

In the `turn` method, the first thing we need to verify is if the block is a bomb. If it is, the user has lost the game. We can then change the image of the Block to be a bomb, display a message of game over and stop the game. Here is the implementation:

```java
public void turn() {
    if(this.bomb) {
        setImage(bombImage);
        game.showText("Game over!", Minesweeper.WIDTH/2, 2);
        Greenfoot.stop();
    }
    else {
        //to do...
    }
}
```

If the block is not a bomb we need to display the number of bombs around it (using the `number variable`). However, if the number is 0, we need to keep turning the surrounding blocks until we find numbers different from 0. Since we can have two different scenarios let's structure things as following:

```java
public void turn() {
    if(this.bomb) {
        setImage(bombImage);
        game.showText("Game over!", Minesweeper.WIDTH/2, 2);
        Greenfoot.stop();
    }
    else {
        //Display number

        if(this.number == 0){
            //turn adjacent blocks
        }
    }
}
```

As for changing the image of the block, we can use the following `GreenfootImage` constructor:

```java
GreenfootImage(java.lang.String string, int size, java.awt.Color foreground, java.awt.Color background)
```

We will then use the `number` as the string, the `CELLSIZE` as the size, black color for the foreground and a transparent color for the background.

```java
public void turn() {
    if(this.bomb) {
        setImage(bombImage);
        game.showText("Game over!", Minesweeper.WIDTH/2, 2);
        Greenfoot.stop();
    }
    else {
        //Display number
        String n = String.valueOf(this.number);
        Color bg = new Color(0, 0, 0, 0); //transparent
        GreenfootImage numberImg = new GreenfootImage(n, game.CELLSIZE, Color.BLACK, bg);
        setImage(numberImg);

        if(this.number == 0){
            //turn adjacent blocks
        }
    }
}
```

Testing our game we can finally see some change in the field. However, the blocks that have a 0 should not only turn themselves but also the ones adjacent to them.

We already know how to get a `List` of adjacent blocks. Now we need to call the turn method again for each adjacent block we get from the one the user has clicked. The turn method can be called a **recursive method** as it calls the same method from inside itself. The following code is meant to show the desired idea, but we will get an error if we try to test it.

```java
public void turn() {
    if(this.bomb) {
        /* code */
    }
    else {
        //Display number
        String n = String.valueOf(this.number);
        Color bg = new Color(0, 0, 0, 0); //transparent
        GreenfootImage numberImg = new GreenfootImage(n, game.CELLSIZE, Color.BLACK, bg);
        setImage(numberImg);

        if(this.number == 0){
            //turn adjacent blocks
            List<Block> neighbours = getNeighbours(1, true, Block.class);
            for(Block b : neighbours) {
                b.turn();
            }
        }
    }
}
```

Our code is now entering an infinite loop. To get a sense of what happens when we execute this code, see the following gif:

![Minesweeper Loop Gif](https://github.com/iptp/minesweeper/blob/Part4/images/loop.gif)

In order to fix our code we need some way to check wether the block that is being analyzed now has already been turned, then we don't need to call the `turn` method again for it. This is called the **base case** and whenever we need recursion we need a base case in order for it to stop, otherwise we will stay in an infinite loop.

See the [Introduction to recursion page](https://github.com/iptp/minesweeper/wiki/Introduction-to-recursion) for details about recursion.

To achieve such result as stated above we will use a `boolean` variable that will say if the block has already been turned or not. Let's initialize it with false in the constructor and make a get method to get the current state of the variable.

```java
public class Block extends Actor {

    /* previous variable declarations */
    private boolean turned;

    public Block() {
        /* previous variable initializations */
        turned = false;
    }

    /* previous methods */
    public boolean isTurned() {
        return this.turned;
    }
}
```

Now back to our `turn` method, instead of turning for every 0 we find let's first check if the zero isn't already turned, that way we won't turn one single block more than one time. Also, we set the `turned` variable to be true whenever we turn a block.

```java
public void turn() {
    if(this.bomb) {
        setImage(bombImage);
        game.showText("Game over!", Minesweeper.WIDTH/2, 2);
        Greenfoot.stop();
    }
    else {
        //Display number
        String n = String.valueOf(this.number);
        Color bg = new Color(0, 0, 0, 0); //transparent
        GreenfootImage numberImg = new GreenfootImage(n, game.CELLSIZE, Color.BLACK, bg);
        setImage(numberImg);

        this.turned = true;

        if(this.number == 0){
            //turn adjacent blocks
            List<Block> neighbours = getNeighbours(1, true, Block.class);
            for(Block b : neighbours) {
                if(!b.isTurned()) {
                    b.turn();
                }
            }
        }
    }
}
```

One single click can open a whole bunch of blocks now:

![Minesweeper Part4 Image1](https://github.com/iptp/minesweeper/blob/Part4/images/minesweeper-part4-image1.png)

<h2 align="center">Part 5 - Checking the victory</h2>

The [Part 5](https://github.com/iptp/minesweeper/tree/Part5) code has an implementation from the code until now.

For the last part of our game we need to check wether the user has won the game after each click. To do so, let's create the `checkWin` method to be called from the `act` method of each `Block` element.

```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            if(game.isFirstPlay()) {
                game.sortBombs(i, j);
                game.updateNumbers();
                game.endFirstPlay();
            }
            turn();
        }

        game.checkWin();
    }
}
```

We have a few ways of checking if the user has won the game. We can, for example, count the number of blocks that hasn't been turned yet, so that if at any time that number matches the number of bombs, we know the player has won.

In the `Minesweeper` class, let's implement the `checkWin` method.

```java
public void checkWin() {
    int unturned = countUnturned();
    if(unturned == bombs) {
        showText("You won!", WIDTH/2, 2);
        Greenfoot.stop();
    }
}
```

##### Exercise 5
Implement the `countUnturned` method to count the number of blocks in the field that hasn't been turned yet. You can use the `isTurned` method that we implemented in the last step. The `countUnturned` method should return a value of type `int`.

[Click to see a possible solution](https://gist.github.com/tibuurcio/03f94e600969546ff770#Exercise-5)

In the [master](https://github.com/iptp/minesweeper/tree/Part5) branch you can find the final implementation of the game with everything commented.

<h2 align="center">Epilogue</h2>

By know you should have a glimpse on how recursion works. To see a more robust version of the game make sure to check the [extra](https://github.com/iptp/minesweeper/tree/extra) branch. The code there gives the user the option to click with the right button of the mouse and put a question marker `?` in the field in order to state that there might be a bomb in the block, as well as some other small additions.

See also the [main](https://github.com/iptp/greenfoot) page for another projects.

#### Exercise Answers

## Exercise 1
```java
public void act() {
    if(Greenfoot.mouseClicked(this)) {
        int mouse = Greenfoot.getMouseInfo().getButton();
        // 1 is left button
        if(mouse == 1) {
            // convert i and j to strings
            String ipos = String.valueOf(this.i);
            String jpos = String.valueOf(this.j);

            //get the middle of the screen
            int w = game.getWidth()/2;
            int h = game.getHeight()/2;

            // draw text in the middle of the screen
            game.drawText(ipos + "," + jpos, w, h);
        }
    }
}
```

<style type="text/css">
/* animated spoiler CSS by Bloggersentral.com */
.spoilerbutton {display:block;margin:5px 0;}
.spoiler {overflow:hidden;background: #f5f5f5;}
.spoiler > div {-webkit-transition: all 0.2s ease;-moz-transition: margin 0.2s ease;-o-transition: all 0.2s ease;transition: margin 0.2s ease;}
.spoilerbutton[value="Show"] + .spoiler > div {margin-top:-100%;}
.spoilerbutton[value="Hide"] + .spoiler {padding:5px;} 
</style> 

# The Minesweeper game

From [Wikipedia](https://en.wikipedia.org/wiki/Minesweeper_(video_game)), Minesweeper is a single-player puzzle video game. The objective of the game is to clear a rectangular board containing hidden "mines" without detonating any of them, with help from clues about the number of neighboring mines in each field. The game originates from the 1960s.

In this project we will learn about recursion while developing a minesweeper game. The game will be developed in three parts and those parts are available as branchs in this github repository for you to download.

Also, this project assumes you know the basics around the Greenfoot software. If you don't, please check the previous lessons [here](https://github.com/iptp/greenfoot).

### Part 1 - Constructing the world

To start, download the part 1 of the project from [here](https://github.com/iptp/minesweeper/tree/Part1). This is the basic project to start our minesweeper game. Inside it you will find two classes. Let's break them down.

<input class="spoilerbutton" type="button" value="Show" onclick="this.value=this.value=='Show'?'Hide':'Show';">
<div class="spoiler"><div>Teste</div></div>
<input type="button" value="Show">
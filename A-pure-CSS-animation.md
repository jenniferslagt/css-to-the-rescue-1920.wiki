# Two pure CSS animations
I made two pure CSS animations in my app: 
1. A milkshake which is getting empty.
2. The pop's logo 

## 1. Making a milkshake which is getting empty.
The result of the milkshake: <br>
![Schermafbeelding 2020-02-26 om 13 17 53](https://user-images.githubusercontent.com/45489420/75344227-7fc44b00-589a-11ea-9cff-822988c546eb.png)

I made a milkshake which is made of pure CSS. I used only some `div`s to show it on my html page:

```
  <div class="total-milkshake"> 
    <div class="milkshake"></div>
    <div class="straw"></div>
  </div>
```

Than I selected the div's with the classes. 

This is the code of the milkshake:

```
.milkshake {
  position: fixed;
  top: 70px;
  left: 4%;
  transform:  translate(-50%, -50%);
  width: 30px;
  height: 55px;
  border: 5px solid #ff0031;
  border-radius: 0% 0% 40% 40% / 50% 50% 50% 50%; /* Getting "the" shape of a milkshake*/
  border-top: transparent; 
  background-image: url("../images/milkshake.png"); /* The milkshake itself */
  background-repeat: repeat-x;
  animation: animate infinite; /* An animation called "animate" will be conducted over and over again*/
  animation-duration: 50s;
  z-index: 2;
  filter: drop-shadow(0 0 0.55rem #ff0031);
}
```


This is the code of the straw: 
```
.straw {
  content: " ";
  position: fixed;
  top: 55px;
  left: 2%;
  width: 70px;  
  height: 5px;
  background: repeating-linear-gradient(
      45deg,
      red,
      white 10px,
      red 10px,
      white 10px);
  border-image-outset: -60px;
  transform: rotate(110deg);
  z-index: 1; 
  }
```

### Adding an animation
At last, I added an animation causing it looks like someone is drinking the milkshake. This animation is based on the background image (which I made in Illustrator CC): <br>

![Schermafbeelding 2020-02-26 om 13 19 11](https://user-images.githubusercontent.com/45489420/75344292-a2566400-589a-11ea-87a7-718e74f3b284.png)
<br>

First I exported this as an SVG file. But unfortunately this didn't work. I had to export this as an PNG-file so you can import this as a background-image.

I used this code to convert the animation: 
```
@keyframes animate {
    100% {
        background-position: 1000px 200px;
    }
}
```
So actually the position of the background changes. Because of the waves I made in the background, it looks like it's getting drinked.

## Sources
I used this youtube video to make this animation. However, I changed the code by using other sources.
[Fill cup with water - Css Loading Page Animation](https://www.youtube.com/watch?v=fKdsaWrrjNM)

I used this source to make the right shapes for the straw and the milkshake:
[The Shapes of CSS | CSS-Tricks](https://css-tricks.com/the-shapes-of-css/)

## 2. The pop's logo
The result: <br>
![Schermafbeelding 2020-02-26 om 13 43 15](https://user-images.githubusercontent.com/45489420/75345993-09294c80-589e-11ea-8192-35379b04d5fb.png)

I started with writing the text of the logo in html:
```
    <h1>Pop's Chock'Lit Shoppe</h1>
```

This is the CSS code I added:
```
h1 {
  color: #ff0031;
  background-color: black;
  font-size: 6vw; /* vw means viewport width */
  top: 150;
  margin: 0 20% 5% 20%;
  width: 50%;
  padding: 4% ;
  text-align: center;
  border: 7px solid #ff0031;
  border-radius: 20px;
  box-shadow: 2px 2px 8px #ff0031; /* Making the neon effect*/
  text-shadow: 1px 1px 8px #ff0031; /* Making the neon effect*/
  animation: text-flicker 2s linear infinite;
}
```

```

h1:after {
  content: "\004F\0050\0045\004E\0020\0032\0034\0020\0048\0052\0053";  /* OPEN 24 HRS (I used CSS entities) */
  font-size: 1.3vw;
  margin-top: 30px;
  margin-left: 35%;
  padding: 5px;
  max-width: 30%;
  border: 2px solid #ff0031;
  border-right: none;
  border-left: none;
  box-shadow: 0.5px 0.5px 3px #ff0031; /* Making the neon effect*/
  display: flex; /* Ensures a line break so the text is below the title */
  justify-content: center;
}
```

This is the animation which happens when a user hovers on the logo
```

@keyframes text-flicker {
0% {
  opacity:0.1;
  text-shadow: 1px 1px 10px #ff0031;
}
2% {
  opacity:0.1;
  text-shadow: 0 0 10px #ff0031;
}
4% {
  opacity:0.8;
  text-shadow: 0 0 10px #ff0031;
}

19% {
  opacity:0.8;
  text-shadow: 0 0 10px #ff0031;
}
21% {
  opacity:0.1;
  text-shadow: 0 0 10px #ff0031;
}
23% {
  opacity:0.8;
  text-shadow: 0 0 10px #ff0031;
}

80% {
  opacity:0.8;
  text-shadow: 0 0 10px #ff0031;
}
83% {
  opacity:0.3;
  text-shadow: 0 0 10px #ff0031;
}
87% {
  opacity:0.8;
  text-shadow: 0 0 10px #ff0031;
}
}
```

But what happens here?
The percentages are moments in the animation. When does something happen? The opacity gives the transparancy of the logo. This creates the flickering effect. The text-shadow gives a special effect. It makes it more "real".
## Making a milkshake which is getting empty.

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
  border-radius: 0% 0% 40% 40% / 50% 50% 50% 50%;
  border-top: transparent; 
  background-image: url("../images/milkshake.png");
  background-repeat: repeat-x;
  animation: animate infinite;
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
At last, I added an animation causing it looks like someone is drinking the milkshake. This animation is based on the background image (which I made in Illustrator CC):

First I exported this as an SVG file. But unfortunately this didn't work. I had to export this as an PNG-file so you can import this as a background-image.

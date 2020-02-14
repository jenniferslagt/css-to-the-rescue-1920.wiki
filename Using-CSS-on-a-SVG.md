## A flickering logo of Pop's

First I made an logo in Illustrator of Pop's which I imported as a PNG file. 
![Schermafbeelding 2020-02-14 om 13 40 53](https://user-images.githubusercontent.com/45489420/74532633-f888e600-4f2f-11ea-98ad-d12a603335b0.png)

Then I decided to important this as a svg file. I copied the code and this is what I've get:
![Schermafbeelding 2020-02-14 om 13 37 50](https://user-images.githubusercontent.com/45489420/74532620-ee66e780-4f2f-11ea-9747-b4e7de13c9f3.png)
Well.. That's a lot of code... 
What if I just write "Pop's Chock'lit Shoppe OPEN 24 HRS" in my HTML file and give this a make over with CSS? 

## Importing SVG codes from Illustrator CC
For the restaurant menu, I needed some neon icons. So I made some with Illustrator and copied the code again. When I loaded this on my HTML page, the SVG was different! The colors are changed. For example: My pizza has two colors: yellow and dark orange. The salami on my pizza supposed to be dark orange, but it's black (looks like it's burned):
![Schermafbeelding 2020-02-14 om 14 09 08](https://user-images.githubusercontent.com/45489420/74535482-35f07200-4f36-11ea-848f-a9406b0ad700.png)

I ask some help and we found out that if you delete all the `mix-blend-mode`, the salami turns orange again!
![Schermafbeelding 2020-02-14 om 14 09 55](https://user-images.githubusercontent.com/45489420/74535495-3852cc00-4f36-11ea-8886-5cb5e7ff2219.png)

But when I refresh the page, it becomes black again.. So I decided the delete the `mix-blend-code` again in my code, but nothing happens. Then I selected the class of the little circles (class="cls-2") and added a color to the stroke:

.cls-2 {
 stroke: orange;
} 



After all, some code of my SVG are way to long:


So I made this shorter by editting my SVG's in illustrator. (Making less paths, circles etc)
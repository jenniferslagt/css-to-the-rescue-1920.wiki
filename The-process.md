## Wednesday 5/2
So today we had an introduction about Cascading Style Sheets (CSS). What can you make with CSS? It's not only about presentation. It's also about interaction like animations and transitions. I am going to make a restaurant menu for Pop's Chock'lit Shoppe (also know as Pop's). I made a wiki page named "Concept" in which I explain more about this. After making some sketches, I presented this and I received a lot of positive feedback. Then I decided to start coding. I made my first animation: a milkshake which is getting empty. I found out that you can make shapes by only using CSS on a div element. So the edges of the milkshake are borders (the glass). The background (the milkshake itself) is actually an animation. In this way, it's moving to the bottom so the milkshake is getting drunk.

## Thursday 6/2
I have read an article about "Progressive Enhancement" for the weekly geek. Progressive Enhancement (PE) is a methodology for developing web applications. It emphasizes core web page content first. It's gives you a basic user experience and it's accessible for all the users. So it works on all the devices and browsers.

In the morning we started with some presentations about the weekly geeks articles. Then I started with coding again. After my milkshake, I decided to make a neon logo of Pop's in Illustrator CC as a SVG-file. There were a lot of elements in this SVG with many classes. I tried to put some CSS on this elements, but I had some struggles unfortunately. For example, you can't use the same CSS properties on a circle element and a text element. 
But after all this details, I found out to make a flickering logo! 

## Friday 7/2
Friday is all about feedback, fixing issues and working on your application. I've got some feedback and made my repository up to date. 

## Wednesday 12/2
I made (literally) a menu for the restaurant with some cool neon icons. I also added a background with a filter (blur) so the focus is more on the content. I had some struggles with the positions on my page. Fixing the layers with `z-index` didn't work, so I used `position:fixed;` so that the objects are always on the same page without any gaps. I also found out that you can use `overflow:hidden` to delete the scrollbar. My next goal is to add some crazy animations (or transitions). 

For example: if you hover on the hamburger a lot of other hamburgers are smashing all over the screen. So if you hover on a element it's affects another element. It sounds easy, but I found out that this is only possible when you have parent and child elements.

## Thursday 13/2
My goal for today is to make my application responsive. You can use flexbox or grid. I started with flexbox, because it seems easier. I followed a tutorial to learn more about it. This was actually very simple: everything worked. We also get a presentation which is about the possibilities of CSS. He also talked about flexbod and grid. It seems that you have more possibilities when you use grid. But I decided to still use flexbox, because I wanted to spend my time on something else. Maybe I can use grid another time :) 

## Extra
I used some time in my vacation to add some extra things.
I started with adding a cool animation with smoke. The smoke is actually video. So the letters "MENU" appear when the smoke is gone. I used a video on youtube to get this animation. I discovered that there is another way of selecting (child) elements. I will write a page in my wiki about this.
Besides, I wanted to add the menu items within the `articles` when a user is hovering on the item. To make this, I used CSS. With `text-content:"";` you can add some text. I also learned what `:after` means. This creates a pseudo-element that is the last child of the selected element. I seems that this is often use to add cosmetic content.

## Wednesday 26/2 
I have written a lot of CSS code. Today I explained a lot in my wiki. I added some pages in which I explain the process of different parts. I also improved some details of my app like the background. I added a animation in which I used a video. But unfortunately the video has an background which is black. This kind of ruined the background idea.. So I decided to split the background in two parts: the top is a wall and the bottom is just a black background.
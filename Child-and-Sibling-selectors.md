### The "Decendant Selector" 
A (basic) Decendant Selector will select a element that is underneath another selector. This element can be three levels within other elements, but I can still be selected. For example, select a list item within a unordered list: 

`ul li { margin: 0 0 5px 0; }`
<br>

### A "Child Combinator Selector" 
A Child Combinator Selector will only select elements that are direct children of an element. So it can only be one level underneath an element. For example:  <br>

`ul > li { margin: 0 0 5px 0; }`
 <br>

This can be very useful, because you don't have to worry about the other element which are under the selected child element.


### The "Adjacent Sibling Combinator"
An Adjacent Sibling Combinator selector allows you to select an (single) element that is directly after another specific element. For example:<br>

`#title + ul { margin-top: 0; } /* Selects an unordered list that directly follows the element with ID title */` <br>

This can be useful to help you styling in a contextual way.
<br>

### The "General sibling combinator"
This one looks a lot like the Adjacent Sibling Combinator. The difference is that the selected element doesn't need to be immediately after the first element, but it can appear anywhere after it.

For example: 

`p~p {}` // The `<p>` elements underneath the `<p>` element are selected.
<br>

<b> So there are three kinds of selectors: 
the child combinator, the adjacent sibling combinator, and the general sibling combinator. </b>


# How did I use this in my code?
First of all, it's a goal to avoid classes. So these selectors are perfect to accomplish this goal. Besides, while using these selectors, it became more clearly which element I am selecting. 

# Examples
I found some examples on stackoverflow which made it more understandable for me: 

![Schermafbeelding 2020-02-20 om 19 42 56](https://user-images.githubusercontent.com/45489420/74967436-419dd600-5419-11ea-976a-10fb372d1e2c.png)


# Source
[Child and Sibling Selectors | CSS Tricks](https://css-tricks.com/child-and-sibling-selectors/) <br>
[Some examples at stackoverflow](https://stackoverflow.com/questions/4502633/how-to-affect-other-elements-when-one-element-is-hovered)
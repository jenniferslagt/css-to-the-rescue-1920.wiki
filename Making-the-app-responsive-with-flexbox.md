## What is flexbox?
Flexbox is a way to make your website responsive. Most of the time, you'll have a container (a parents) and some items inside the container (children).

## How works flexboc?
`Display: flex` puts items side to side. You can use `flex` which determines the size of the children. If you use `flex: 1;` the boxes of the items will have the same size. If you use `flex: 2`, the item of this will get more space and it will become bigger. So the value of flex determines the size of the box. <br>
<br>
You can also change the order of the items with `order: 1`. The number (value) determines in which order the items will present. <br>
<br>

If you use `align-items:` on the container to adjust the place of the items. This values are available:
- `flex-start`: the box is adjust to the size of the content. Besides, it alines itself at the top of the container.
- `flex-end`: the elements aline at the bottom of the container.<br>
<br>

`aling-items: center` moves the content to the center. The default is actually `align-items: stretch;`.
You can also determine the direction of the items with `flex-direction`. If the value is `row`, it will align horizontally. If the value is `column`, it will align vertically. <br>
<br>

Tip: keep in mind that the width can affects the spaces between the items.
<br>

 
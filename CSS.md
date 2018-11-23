* [Add CSS cursor property when using “pointer-events: none”](https://stackoverflow.com/questions/25654413/add-css-cursor-property-when-using-pointer-events-none)  
	Using `pointer-events: none` will disable all mouse interactions with that element. If you wanted to change the `cursor` property, you would have to apply the changes to the parent element. You could wrap the link with an element and add the `cursor` property to it.   

   ```html
	<span class="wrapper">
	    <a href="#">Some Link</a>
	</span> 
   ```   

   ```css
	.wrapper {
	    position: relative;
	    cursor: text;  /* This is used */
	}
	.wrapper a {
	    pointer-events: none;
	}
   ```
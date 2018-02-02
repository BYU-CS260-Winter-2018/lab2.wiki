## Create a form

Write code for a basic form:

```
<form>
  <label>Enter a Utah city</label>
  <input id="weatherInput" type="text"></input><br/>
  <div id="hint">
  </div>
  <input id="weatherSubmit" type="submit" value="Submit"></input>
</form>
<div id="hint">
</div>
```

## Write an input handler

We will write JavaScript and JQuery inside the `script.js` file. Notice how this file is loaded from `index.html`. To get this code to execute, we wrap it in the ready event.

```
$(document).ready(function() {
    // bind on input changes
    // don't use change() or keypress()
    // https://gist.github.com/brandonaaskov/1596867
    $('#weatherInput').bind('input', function(){
	var input = $('#weatherInput').val();
        console.log(input);
    });
});
```

Notice how we use JQuery to find the `#weatherInput` element on the page, then bind the `input` function to this element. You can also attach an event listener for a keypress event, but binding input is [considered better practice](https://gist.github.com/brandonaaskov/1596867). Inside of the function we bind, we get the value of the input field and then print it to the console. Make sure this is working.

## Call the city API

Dr. Clement has written a simple API to get a list of cities in Utah. You can play with this API by visiting [this link](http://bioresearch.byu.edu/cs260/jquery/getcity.cgi?q=Pr), which searches for "Pr" in the API. You can try other values on the URL bar of your browser.

To use this API, use the JQuery [ajax method](http://api.jquery.com/jquery.ajax/). You'll want to put this code after the output to console.

```
	$.ajax({
	    url: "http://bioresearch.byu.edu/cs260/jquery/getcity.cgi?q="+input,
	    dataType: "json",
	    success: function(json) {
		var result;
		result = "<p>Suggestions</p><ul>";
		json.forEach(function(item) {
		    result += "<li> "+item.city;
		});
		result += "</ul>";
		$("#hint").html(result);
	    },
	    error: function(jqXHR, textStatus,errorThrown) {
		console.log('getJSON request failed! ' + textStatus); 
	    }
	});
```

This uses JQuery to visit the given URL. On success, JQuery will call the function listed in the success element of the supplied object. You might try printing the result to the console to inspect it. You will find that the API returns a JSON list of cities. We can loop through this list, creating an unordered list in HTML, and then use JQuery to set the `#hint` div to contain this list. If an error occurs, the error function you supply will instead be called.


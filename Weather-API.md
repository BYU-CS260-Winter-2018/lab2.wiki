## Write a submit handler

The first step is to create a submit handler that is called whenever the Submit button is pressed. Inside the same `script.js` file, add the following event handler:

```
    $("#weatherSubmit").click(function(e) {
	e.preventDefault();
	var value = $("#weatherInput").val();
        console.log(value);
    });
```

Here, we are using JQuery to find the `#weatherSubmit` element, then attach a click event handler. In this event handler we first suppress the default event handler, which prevents the page from reloading. We then get the value of the input field and print it to the console to demonstrate that the event handler works.

## Call the Weather API

Weather Underground has written a simple API to get a list of cities in Utah. You can see documentation of this API by visiting [this link](https://www.wunderground.com/weather/api/d/docs). At this link, you will need to follow the instructions to get an API key.

Once you have an API key, you can call the API, again using the JQuery ajax() method. **You will need to supply your own API key where it says APIKEY.**

```
	var myurl= "https://api.wunderground.com/api/APIKEY/geolookup/conditions/q/UT/";
	myurl += value;
	myurl += ".json";
	$.ajax({
	    url : myurl,
	    dataType : "json",
	    success : function(json) {
		console.log(json);
		var location = json['location']['city'];
		var temp_string = json['current_observation']['temperature_string'];
		var current_weather = json['current_observation']['weather'];
		var results = "<ul>";
		results += "<li>Location: "+location + "</li>";
		results += "<li>Temperature: "+temp_string  + "</li>";
		results += "<li>Weather: "+current_weather  + "</li>";
		results += "</ul>";
		$("#weatherResults").html(results);
	    }
	});
```

This uses JQuery to visit the given URL. On success, JQuery will call the function listed in the success element of the supplied object. We have a statement to print to the console so you can inspect the results. You will find that the API returns a JSON object. We can use this object to create an unordered list displaying the weather, and then use JQuery to set the `#weatherResults` div to contain this list. You could also supply a function to call in case of an error.

## Give credit to Weather Underground

One of the requirements for using the Weather Underground API is to give them credit on your site. You can see their [logo usage guide](https://www.wunderground.com/weather/api/d/docs?d=resources/logo-usage-guide&MR=1).

Add a short statement and an image to your page to do this. You can find an image in the `images` folder.

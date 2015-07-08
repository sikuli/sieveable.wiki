# Searching for UI Examples


## Sign Up
**Example:** Apps that have a Sign up Button

```
MATCH app
WHERE
    <Button android:text="Sign Up"/>
RETURN app
```

**Example:** Apps that have a Sign up TextView

```
MATCH app
WHERE
    <TextView android:text="Sign Up"/>
RETURN app
```
**Screenshots of the returned apps:**
App: Airbnb, version: 3.14.0

[[images/com.airbnb.android-160355.png]] 

## Lists
**Example:**

```
MATCH app
WHERE
    <ListView>
        <FrameLayout/>
        <FrameLayout/>
    </ListView>
RETURN app
```

## Navigation Drawer
**Example**:

```
MATCH app
WHERE
	<android.support.v4.widget.DrawerLayout>
	    <RelativeLayout>
	       <View/>
	       <FrameLayout/>
	    </RelativeLayout>
	</android.support.v4.widget.DrawerLayout>
RETURN app
```
**Screenshots of the returned apps:**
App: Planet Fitness, version: 3.8

[[images/GymLocator.aurnh.com-42.png]]


# Advanced Examples
## JSON Response
You can send an HTTP request to Sieveable and receiev a JSON response from sieveable's server.

## Get all Buttons' text values
```
MATCH app
WHERE
    <TextView android:text="(*)"/>
RETURN app
```
**Example:**
In this example, we use a user-friendly cURL-like tool named [HTTPie]('https://github.com/jkbrzt/httpie') to send an HTTP GET request to the server for the query shown above.

```
http GET http://localhost:3000/q/json \
queryText=='MATCH app\
WHERE\
<TextView android:text="(*)"/>\
RETURN app, $1'
```
Below is a portion of the response:

```JSON
    {
        "app": {
            "id": "com.google.android.videos-32251", 
            "packageName": "com.google.android.videos", 
            "version": "32251"
        }, 
        "listing": {}, 
        "manifest": {}, 
        "ui": {
            "returnAttributes": {
                "$1": [
                    "Age", 
                    "Born", 
                    "More episodes available in the Play Store.", 
                    "Depending on your data plan, downloading videos when not connected to Wi-Fi may result in additional charges.", 
                    "You can change this any time in Settings.", 
                    "You can change this any time in Settings.", 
                    "To seek precisely, drag or swipe here", 
                    "To seek precisely, drag or swipe here", 
                    "Help", 
                    "Help", 
                    "Searching for devices…", 
                    "Just missed", 
                    "Show cards", 
                    "What’s this song?"
                ]
            }
        }
    }, 
```

You may also rename the default $1 field using any alias you like.

**Example:**

```
http GET http://localhost:3000/q/json \
queryText=='MATCH app\
WHERE\
<TextView android:text="(*)"/>\
RETURN app, u$1 as buttonText'
```
Notice the u in u$1 for the UI field. If you have more than one field, you can do: ```Return app, u$1 as foo, u$2 as bar``` and so on.



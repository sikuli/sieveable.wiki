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
You can send an HTTP GET request to Sieveable and receive a JSON response from sieveable's server.

## Get Button text values
```
MATCH app
WHERE
    <Button android:text="(*)"/>
RETURN app
```
**Example:**
In this example, we use a user-friendly cURL-like tool named [HTTPie]('https://github.com/jkbrzt/httpie') to send an HTTP GET request to the server for the query shown above.

```
http GET http://localhost:3000/q/json \
queryText=='MATCH app\
WHERE\
<Button android:text="(*)"/>\
RETURN app, $1'
```
Below is a portion of the response:

**Response:**

```JavaScript
    {
        "app": {
            "id": "com.google.android.apps.books-20921", 
            "packageName": "com.google.android.apps.books", 
            "version": "20921"
        }, 
        "listing": {}, 
        "manifest": {}, 
        "ui": {
            "returnAttributes": {
                "$1": [
                    "Rate & review", 
                    "Share", 
                    "Add account", 
                    "Wikipedia", 
                    "Search", 
                    "Rate & review", 
                    "Share", 
                    "Rate & review", 
                    "Share"
                ]
            }
        }
    } 
```

You may also rename the default $1 field using any alias you like.

**Example:**

```
http GET http://localhost:3000/q/json \
queryText=='MATCH app\
WHERE\
<Button android:text="(*)"/>\
RETURN app, u$1 as buttonText'
```
Notice the u in u$1 for the UI field. If you have more than one field, you can do: ```Return app, u$1 as foo, u$2 as bar``` and so on.

**Response:**

```JavaScript
 {
        "app": {
            "id": "com.outfit7.talkingtom-73", 
            "packageName": "com.outfit7.talkingtom", 
            "version": "73"
        }, 
        "listing": {}, 
        "manifest": {}, 
        "ui": {
            "returnAttributes": {
                "buttonText": [
                    "Upload to Facebook", 
                    "Upload to YouTube", 
                    "Upload to Renren", 
                    "Upload to Facebook", 
                    "Upload to Renren", 
                    "Upload to YouTube", 
                    "OK", 
                    "Upload to Facebook", 
                    "Upload to YouTube", 
                    "Upload to Renren"
                ]
            }
        }
    }
```



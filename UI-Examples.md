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

# User Interface Search
Sieveable can search for apps by providing it with  example elements from the layout files that define the appearance of the app's user interfaces.

## Syntax:

A valid XML element or multiple elements using Android's XML layout syntax. For more information, see the [official Android Layout documentation](http://developer.android.com/guide/topics/ui/declaring-layout.html).

## Sieveable UI Query Examples:

- Find apps that have a LinearLayout with at least five Buttons.

```
MATCH app
WHERE
    <LinearLayout>
        <Button/>
        <Button/>
        <Button/>
        <Button/>
        <Button/>
    </LinearLayout>
RETURN app
```

- Find apps that use a navigation drawer.

```
MATCH app
WHERE
    <android.support.v4.widget.DrawerLayout>
        <RelativeLayout/>
    </android.support.v4.widget.DrawerLayout>
RETURN app
```

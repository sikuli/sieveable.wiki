# App Manifest Search
Sieveable can search for apps by providing it with  example elements from the AndroidManifest.xml file.

## Syntax:

A valid XML element or multiple elements according to the AndroidManifest.xml syntax. For more information, see the [official Android manifest documentation](http://developer.android.com/guide/topics/manifest/manifest-intro.html).

## Sieveable Manifest Query Examples:

- Find apps that request the Camera permission.

```
MATCH app
WHERE
<uses-permission android:name="android.permission.CAMERA"/>
RETURN app
```

- Find apps that request at least 10 permissions.

```
MATCH app
WHERE
    <manifest>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
        <uses-permission/>
    </manifest>
RETURN app
```

# Searching for UI Examples



## Common Screens
- Sign in / Login

```xml
MATCH app
WHERE
    <Button android:text="Sign In"/>
RETURN app
```
- Signup / Register

```xml
MATCH app
WHERE
    <EditText android:inputType="textEmailAddress"/>
    <EditText android:inputType="textPassword"/>
    <EditText/>
    <Button/>
RETURN app
```
- Settings / Preferences

```xml
MATCH app
WHERE
    <PreferenceScreen>
        <ListPreference/>
    </PreferenceScreen>
    <code class=" android.content.Context" method="getSharedPreferences"/>
RETURN app
```
- Profile

```xml
MATCH app
WHERE
    <LinearLayout>
        <RelativeLayout>
            <ImageView/>
        </RelativeLayout/>
        <RelativeLayout>
            <TextView/>
        </RelativeLayout>
    </LinearLayout/>
    
RETURN app
```
- Maps

```xml
MATCH app
WHERE
    <uses-library android:name="com.google.android.maps"/>
    <com.google.android.maps.MapView/>
    <code class="com.google.android.gms.maps.MapFragment" method="getMapAsync"/>
RETURN app
```
- Forms

```xml
MATCH app
WHERE
    <ScrollView>
        <TextView/>
        <EditText/>
        <EditText/>
        <Button/>
    <ScrollView/>
RETURN app
```

- List of items

```xml
MATCH app
WHERE
    <LinearLayout>
        <TextView/>
    </LinearLayout>
    <code class="android.widget.AbsListView" method="setAdapter"/>
RETURN app
```

## Data Views
- Infinite Scrolling

```xml
MATCH app
WHERE
    <code class="android.widget.AbsListView.OnScrollListene" method="onScroll"/>
    <code class="android.widget.AbsListView.OnScrollListene" method="onScrollStateChanged"/>
RETURN app
```
- Horizontal Scrolling
- a) Horizontal ListView Using a third party library.
   
```xml
MATCH app
WHERE
    <org.lucasr.twowayview.widget.TwoWayView/>
RETURN app
```
- b) Horizontal ScrollView

```xml
MATCH app
WHERE
    <HorizontalScrollView>
        <android:orientation="horizontal"/>
    </HorizontalScrollView>
RETURN app
```

- Vertical ScrollView

```xml
MATCH app
WHERE
<ScrollView>
    <LinearLayout android:orientation="vertical"/>
</ScrollView>
RETURN app
```
- Scrollable TextView

```xml
MATCH app
WHERE
    <TextView android:scrollbars="vertical"/>
RETURN app
```

- Pull to Refresh

```xml
MATCH app
WHERE
    <android.support.v4.widget.SwipeRefreshLayout>
        <ListView/>
    </android.support.v4.widget.SwipeRefreshLayout>
    <code class="android.support.v4.widget.SwipeRefreshLayout" method="setOnRefreshListener" />
RETURN app
```

## Dialogs
- Alert Dialogs

```xml
MATCH app
WHERE
    <LinearLayout>
        <Button/>
    </LinearLayout>
    <code class="android.app.AlertDialog" method="setMessage"/>
    <code class="android.app.Dialog" method="show"/>
RETURN app
```
- TimePicker Dialogs

```xml
MATCH app
WHERE
    <code class="android.app.TimePickerDialog.OnTimeSetListener" method="onTimeSet"/>
RETURN app
```
- DatePicker Dialogs

```xml
MATCH app
WHERE
    <code class="android.app.DatePickerDialog" method="getDatePicker"/>
RETURN app
```

## UI components
- App Rating

```xml
MATCH app
WHERE
    <code class="android.app.AlertDialog.Builder" method="create"/>
    <Button android:text="(Rate*)">
RETURN app
```
- Toggle Button

```xml
MATCH app
WHERE
    <ToggleButton/>
    <code class="android.widget.CompoundButton" method="isChecked"/>
RETURN app
```

- Switch Button
- 
```xml
MATCH app
WHERE
    <Switch/>
    <code class="android.widget.CompoundButton" method="isChecked"/>
RETURN app
```

- 4 Star Rating bar

```xml
MATCH app
WHERE
    <RatingBar android:numStars="4"/>
    <code class="android.widget.RatingBar" method="getRating"/>
RETURN app
```


# Navigation

- Action Bar with Tabs

```xml
MATCH app
WHERE
    <code class="android.app.ActionBar.Tab" method="setTabListener"/>
    <code class="android.app.ActionBar" method="addTab"/>
RETURN app
```
- Navigation Drawer

```xml
MATCH app
WHERE
    <android.support.v4.widget.DrawerLayout>
    <code class="android.widget.ListView" method="setAdapter"/>
RETURN app
```
- Up Button

```xml
MATCH app
WHERE
    <code class="android.app.ActionBar" method="setDisplayHomeAsUpEnabled"/>
RETURN app
```
- Swipe Views (View Pager with Fragment)

```xml
MATCH app
WHERE
    <android.support.v4.view.ViewPager>
    <code class="android.support.v4.view.ViewPager" method="setAdapter"/>
    <code class="android.support.v4.app.FragmentPagerAdapter" method="getItem"/>
RETURN app
```
- Fragments

```xml
MATCH app
WHERE
    <fragment/>
    <code class="android.app.Fragment" method="onCreate"/>
RETURN app
```
## Interactions
- Contextual menu for any view.

```xml
MATCH app
WHERE
    <code class="
android.view.ActionMode.Callback" method="onActionItemClicked"/>
    <code class="android.view.View" method="startActionMode"/>
RETURN app
```

- Popup Menu

```xml
MATCH app
WHERE
    <menu>
        <item/>
        <item/>
    </menu>
    <code class="android.widget.PopupMenu" method="getMenuInflater"/>
    <code class="android.widget.PopupMenu" method="show"/>
RETURN app
```
- Action Bar with actions

```xml
MATCH app
WHERE
    <menu>
        <item android:showAsAction="ifRoom"/>
    </menu>
    <code class="android.app.Activity" method="getMenuInflater"/>>
RETURN app
```
# Python Folium Complete Reference Card

## Installation and Import

```python
pip install folium
import folium
import pandas as pd
import numpy as np
```

## Basic Map Creation

### Core Map Function

```python
# Basic map
m = folium.Map(
    location=[latitude, longitude],
    zoom_start=10,
    tiles='OpenStreetMap',  # Default tile layer
    attr='Custom attribution'
)
```

### Map Parameters

|Parameter   |Type   |Description                  |Default        |
|------------|-------|-----------------------------|---------------|
|`location`  |list   |[lat, lng] center coordinates|[0, 0]         |
|`zoom_start`|int    |Initial zoom level (1-18)    |10             |
|`tiles`     |str    |Tile layer name              |‘OpenStreetMap’|
|`attr`      |str    |Custom attribution           |None           |
|`width`     |str/int|Map width                    |‘100%’         |
|`height`    |str/int|Map height                   |‘100%’         |
|`left`      |str    |Left margin                  |‘0%’           |
|`top`       |str    |Top margin                   |‘0%’           |
|`position`  |str    |CSS position                 |‘relative’     |

## Tile Layers

### Built-in Tile Options

```python
# Popular tile layers
tiles_options = [
    'OpenStreetMap',
    'Stamen Terrain',
    'Stamen Toner',
    'Stamen Watercolor',
    'CartoDB positron',
    'CartoDB dark_matter',
    'OpenStreetMap'
]

# Custom tile layer
folium.TileLayer(
    tiles='https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png',
    attr='OpenTopoMap',
    name='OpenTopoMap',
    overlay=False,
    control=True
).add_to(m)
```

## Markers and Popups

### Basic Markers

```python
# Simple marker
folium.Marker(
    location=[lat, lng],
    popup='Popup text',
    tooltip='Tooltip text',
    icon=folium.Icon()
).add_to(m)

# Custom icon marker
folium.Marker(
    location=[lat, lng],
    popup=folium.Popup('HTML popup', max_width=300),
    tooltip='Hover text',
    icon=folium.Icon(
        color='red',
        prefix='fa',
        icon='info-sign'
    )
).add_to(m)
```

### Icon Parameters

|Parameter|Options                                                                                                                                                                                                 |Description        |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
|`color`  |‘red’, ‘blue’, ‘green’, ‘purple’, ‘orange’, ‘darkred’, ‘lightred’, ‘beige’, ‘darkblue’, ‘darkgreen’, ‘cadetblue’, ‘darkpurple’, ‘white’, ‘pink’, ‘lightblue’, ‘lightgreen’, ‘gray’, ‘black’, ‘lightgray’|Icon color         |
|`icon`   |Font Awesome or Bootstrap icons                                                                                                                                                                         |Icon name          |
|`prefix` |‘fa’, ‘glyphicon’                                                                                                                                                                                       |Icon prefix        |
|`angle`  |0-360                                                                                                                                                                                                   |Icon rotation angle|

### Specialized Markers

```python
# Circle marker
folium.CircleMarker(
    location=[lat, lng],
    radius=20,
    popup='Circle popup',
    color='blue',
    fill=True,
    fillColor='lightblue',
    fillOpacity=0.7
).add_to(m)

# Circle (geographic)
folium.Circle(
    location=[lat, lng],
    radius=1000,  # meters
    popup='Circle',
    color='red',
    fill=False
).add_to(m)

# DivIcon (HTML marker)
folium.Marker(
    location=[lat, lng],
    icon=folium.DivIcon(
        html='<div style="color: red;">Custom HTML</div>',
        icon_size=(20, 20),
        icon_anchor=(10, 10)
    )
).add_to(m)
```

## Vector Layers

### Lines and Polygons

```python
# PolyLine
folium.PolyLine(
    locations=[[lat1, lng1], [lat2, lng2], [lat3, lng3]],
    color='blue',
    weight=5,
    opacity=0.8
).add_to(m)

# Polygon
folium.Polygon(
    locations=[[lat1, lng1], [lat2, lng2], [lat3, lng3], [lat1, lng1]],
    color='red',
    fill=True,
    fillColor='yellow',
    fillOpacity=0.5
).add_to(m)

# Rectangle
folium.Rectangle(
    bounds=[[lat1, lng1], [lat2, lng2]],
    color='green',
    fill=True,
    fillOpacity=0.3
).add_to(m)
```

### Vector Parameters

|Parameter    |Type |Description         |
|-------------|-----|--------------------|
|`color`      |str  |Border color        |
|`weight`     |int  |Border width        |
|`opacity`    |float|Border opacity (0-1)|
|`fill`       |bool |Fill the shape      |
|`fillColor`  |str  |Fill color          |
|`fillOpacity`|float|Fill opacity (0-1)  |
|`dashArray`  |str  |Dash pattern        |

## Feature Groups and Layer Control

```python
# Feature groups for organizing layers
marker_group = folium.FeatureGroup(name='Markers')
line_group = folium.FeatureGroup(name='Lines')

# Add markers to groups
folium.Marker([lat, lng]).add_to(marker_group)
folium.PolyLine(locations).add_to(line_group)

# Add groups to map
marker_group.add_to(m)
line_group.add_to(m)

# Add layer control
folium.LayerControl().add_to(m)
```

## Choropleth Maps

```python
# Choropleth with GeoJSON
m = folium.Map(location=[lat, lng], zoom_start=6)

folium.Choropleth(
    geo_data=geojson_data,  # GeoJSON data
    name='choropleth',
    data=df,  # Pandas DataFrame
    columns=['State', 'Unemployment'],  # [key_column, value_column]
    key_on='feature.properties.NAME',  # GeoJSON property to match
    fill_color='YlOrRd',
    fill_opacity=0.7,
    line_opacity=0.2,
    legend_name='Unemployment Rate (%)'
).add_to(m)
```

### Choropleth Parameters

|Parameter       |Type     |Description               |
|----------------|---------|--------------------------|
|`geo_data`      |str/dict |GeoJSON data or file path |
|`data`          |DataFrame|Data to visualize         |
|`columns`       |list     |[key_column, value_column]|
|`key_on`        |str      |GeoJSON property path     |
|`fill_color`    |str      |Color scheme              |
|`bins`          |list/int |Data bins                 |
|`nan_fill_color`|str      |Color for NaN values      |

### Color Schemes

```python
color_schemes = [
    'BuGn', 'BuPu', 'GnBu', 'OrRd', 'PuBu', 'PuBuGn', 'PuRd', 'RdPu',
    'YlGn', 'YlGnBu', 'YlOrBr', 'YlOrRd', 'Blues', 'Greens', 'Greys',
    'Oranges', 'Purples', 'Reds', 'BrBG', 'PiYG', 'PRGn', 'PuOr',
    'RdBu', 'RdGy', 'RdYlBu', 'RdYlGn', 'Spectral'
]
```

## Plugins

### Marker Clusters

```python
from folium.plugins import MarkerCluster

# Create marker cluster
marker_cluster = MarkerCluster().add_to(m)

# Add markers to cluster
for lat, lng in coordinates:
    folium.Marker([lat, lng]).add_to(marker_cluster)
```

### Heat Maps

```python
from folium.plugins import HeatMap

# Heat map data: [[lat, lng, weight], ...]
heat_data = [[lat, lng, value] for lat, lng, value in data]

HeatMap(heat_data).add_to(m)

# Advanced heat map
HeatMap(
    heat_data,
    min_opacity=0.2,
    max_zoom=18,
    radius=15,
    blur=15,
    gradient={'0.4': 'blue', '0.65': 'lime', '1': 'red'}
).add_to(m)
```

### Time-based Plugins

```python
from folium.plugins import TimestampedGeoJson

# Timestamped GeoJSON
TimestampedGeoJson(
    geojson_data,
    period='P1D',  # Period
    duration='P1D',  # Duration
    auto_play=False,
    loop=False
).add_to(m)
```

### Drawing Tools

```python
from folium.plugins import Draw

# Add drawing tools
Draw(
    draw_options={
        'polyline': True,
        'polygon': True,
        'circle': True,
        'rectangle': True,
        'marker': True,
        'circlemarker': False
    },
    edit_options={'edit': True}
).add_to(m)
```

### Measurement Tool

```python
from folium.plugins import MeasureControl

MeasureControl().add_to(m)
```

## Complete Methods Reference Table

|Method/Class           |Purpose              |Key Parameters             |Example                                             |
|-----------------------|---------------------|---------------------------|----------------------------------------------------|
|`folium.Map()`         |Create base map      |location, zoom_start, tiles|`Map([40.7, -74], zoom_start=10)`                   |
|`folium.Marker()`      |Add marker           |location, popup, icon      |`Marker([40.7, -74], popup='NYC')`                  |
|`folium.CircleMarker()`|Add circle marker    |location, radius, color    |`CircleMarker([40.7, -74], radius=10)`              |
|`folium.Circle()`      |Add geographic circle|location, radius, color    |`Circle([40.7, -74], radius=1000)`                  |
|`folium.PolyLine()`    |Add line             |locations, color, weight   |`PolyLine([[40.7, -74], [40.8, -74.1]])`            |
|`folium.Polygon()`     |Add polygon          |locations, color, fill     |`Polygon([[40.7, -74], [40.8, -74.1], [40.8, -74]])`|
|`folium.Rectangle()`   |Add rectangle        |bounds, color, fill        |`Rectangle([[40.7, -74], [40.8, -74.1]])`           |
|`folium.Choropleth()`  |Choropleth map       |geo_data, data, columns    |`Choropleth(geo_data=geo, data=df)`                 |
|`folium.GeoJson()`     |Add GeoJSON          |data, style_function       |`GeoJson(geojson_data)`                             |
|`folium.Icon()`        |Custom icon          |color, icon, prefix        |`Icon(color='red', icon='info-sign')`               |
|`folium.DivIcon()`     |HTML icon            |html, icon_size            |`DivIcon(html='<b>Text</b>')`                       |
|`folium.Popup()`       |Custom popup         |html, max_width            |`Popup('Content', max_width=300)`                   |
|`folium.Tooltip()`     |Custom tooltip       |text, permanent            |`Tooltip('Hover text')`                             |
|`folium.FeatureGroup()`|Group layers         |name                       |`FeatureGroup(name='My Group')`                     |
|`folium.LayerControl()`|Layer control        |position                   |`LayerControl()`                                    |
|`folium.TileLayer()`   |Custom tiles         |tiles, attr, name          |`TileLayer(tiles='https://...', name='Custom')`     |

## Advanced Techniques

### Custom Styling Functions

```python
# Style function for GeoJSON
def style_function(feature):
    return {
        'fillColor': '#ffff00',
        'color': 'black',
        'weight': 2,
        'fillOpacity': 0.7,
    }

folium.GeoJson(
    geojson_data,
    style_function=style_function
).add_to(m)
```

### Conditional Styling

```python
def style_function(feature):
    value = feature['properties']['value']
    if value > 50:
        return {'fillColor': 'red', 'color': 'red'}
    elif value > 25:
        return {'fillColor': 'yellow', 'color': 'orange'}
    else:
        return {'fillColor': 'green', 'color': 'green'}
```

### Interactive Features

```python
# Add click events
def on_click(feature):
    return f"Clicked on {feature['properties']['name']}"

folium.GeoJson(
    geojson_data,
    popup=folium.GeoJsonPopup(fields=['name', 'value']),
    tooltip=folium.GeoJsonTooltip(fields=['name'])
).add_to(m)
```

### Saving Maps

```python
# Save as HTML
m.save('map.html')

# Get HTML representation
html_string = m._repr_html_()

# Save as PNG (requires additional setup)
# m.save('map.png')
```

### Map Bounds and Fitting

```python
# Fit map to markers
sw = df[['latitude', 'longitude']].min().values.tolist()
ne = df[['latitude', 'longitude']].max().values.tolist()
m.fit_bounds([sw, ne])

# Set specific bounds
m.fit_bounds([[lat1, lng1], [lat2, lng2]])
```

## Performance Tips

1. **Use MarkerCluster** for many markers (>100)
1. **Limit data points** in heat maps
1. **Simplify GeoJSON** for better performance
1. **Use FeatureGroups** to organize layers
1. **Consider data sampling** for large datasets

## Common Use Cases

### 1. Basic Point Map

```python
m = folium.Map(location=[40.7, -74], zoom_start=10)
for _, row in df.iterrows():
    folium.Marker(
        [row['lat'], row['lng']],
        popup=row['name']
    ).add_to(m)
```

### 2. Clustered Points

```python
from folium.plugins import MarkerCluster
m = folium.Map(location=[40.7, -74], zoom_start=10)
marker_cluster = MarkerCluster().add_to(m)
for _, row in df.iterrows():
    folium.Marker([row['lat'], row['lng']]).add_to(marker_cluster)
```

### 3. Heat Map

```python
from folium.plugins import HeatMap
heat_data = [[row['lat'], row['lng']] for _, row in df.iterrows()]
HeatMap(heat_data).add_to(m)
```

### 4. Choropleth Map

```python
folium.Choropleth(
    geo_data=states_geo,
    name='choropleth',
    data=state_data,
    columns=['State', 'Value'],
    key_on='feature.properties.NAME',
    fill_color='YlOrRd',
    legend_name='Value'
).add_to(m)
```

This reference card covers all the essential Folium functionality you’ll need for creating interactive maps in Python!
# Why Here?

A classroom globe of natural disasters since 1998. Spin it, tap a pin, and work out why that disaster turned out the way it did.

Made by [Hasvi Muriki](https://hasvimuriki.com).

## What you can do

- Explore 64 big disasters. Each one asks a "why?" question with three answers, then explains what happened.
- Take an eight-question quiz. Some questions ask why, some ask what you'd do, and some ask you to put a pin in the globe.
- Show all 8,035 records and search them by type and country.
- Watch the years play from 1998 to 2026.
- Switch between English, Hindi and Telugu. The 64 stories are only in English so far.

## Run it on your computer

There's nothing to install or build, but the page needs a web server to load its data. Double-clicking `index.html` won't work. With Python installed, run this in the folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

| File | What's in it |
|---|---|
| `index.html` | The page and its styling |
| `globe.js` | The 3D globe, the pins and the animations |
| `app.js` | The blackboard, the quiz and the search |
| `text.js` | Buttons and general text in all three languages |
| `stories.json` | The 64 stories and their quiz answers |
| `disasters.csv` | All 8,035 records |
| `world.json` | Country shapes |

To change a story, edit `stories.json`. In each `opts` list, the first answer is the correct one. The page shuffles them. Keep the stories in the same order, because `disasters.csv` points to them by number.

## Where the data comes from

- Earthquakes and eruptions: NOAA NCEI
- Cyclones: NOAA IBTrACS. The earthquake and cyclone files were prepared by [Live Atlas](https://github.com/liveatlasearth) (CC BY 4.0).
- Floods: [Dartmouth Flood Observatory](https://floodobservatory.colorado.edu/), free for research and education. Ask them before any commercial use.
- Landslides: NASA Global Landslide Catalog
- Map shapes: Natural Earth
- More than 130 events were added by hand from Wikipedia lists and news reports.

## What's missing

This isn't every disaster. The flood archive stops in 2019, landslides are mostly from 2007 to 2017, and only major wildfires, heatwaves and droughts are included. Death counts are estimates, and sources often disagree.

The explanations haven't been checked by an expert yet. If you spot a mistake, please open an issue.

## Built with

[three.js](https://threejs.org), [D3](https://d3js.org) and [TopoJSON](https://github.com/topojson/topojson). The code was written with help from Claude.

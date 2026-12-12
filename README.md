# Time Use vs. Happiness: Interactive Visualization

**Cornell University · INFO 3300 (Data-Driven Web Applications) · Project 2 · Fall 2024**

An interactive D3.js visualization comparing how people in different countries spend their day (work, sleep, shopping, leisure, and more) with how happy those countries are, according to the World Happiness Report.

![Screenshot of the visualization](screenshot.png)

## Features

- **Linked world map and scatterplot.** The map shows the 28 countries that appear in both datasets. The scatterplot plots each of them by a time-use category (x-axis) against a happiness metric (y-axis).
- **Select a country in either view.** Clicking a country on the map highlights its point on the scatterplot in pink, and clicking a point highlights its country on the map. Either way, the name of the selected country appears above the map.
- **Choose the axes.** The side panel's buttons switch the x-axis among 14 time-use categories and the y-axis among 8 happiness metrics. The axes, gridlines and points update when you switch.
- **Hover feedback.** Countries and points get a red outline on hover, and buttons grow and turn bold. The selected axis buttons stay gray.

## Running it

No build step or install is needed. Either:

- **Open `index.html` directly** in a browser, or
- **Serve the folder** with a local server, such as VS Code's Live Server extension or `python3 -m http.server`.

An internet connection is required, because D3 and TopoJSON load from d3js.org.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Page layout and all of the D3 code (map, scatterplot, interactions) |
| `styles.css` | Styling: gradient background, buttons, layout |
| `happiness.csv` | World Happiness Report: score, rank, GDP per capita, social support, etc. |
| `time_use.csv` | Average minutes per day spent on each activity, by country |
| `ne_1.json` | Natural Earth country boundaries (TopoJSON) |
| `data.js` | The three data files above in one script, so the page also works when opened as a local file (browsers block `d3.csv`/`d3.json` requests on `file://` pages) |
| `p2.pdf` | Final report: data description, design rationale, and the story |

If you edit the CSV or JSON files, rebuild `data.js`:

```sh
python3 -c 'import json;r=lambda f:open(f,encoding="utf-8-sig").read();open("data.js","w").write("const HAPPINESS_CSV = "+json.dumps(r("happiness.csv"))+";\nconst TIME_USE_CSV = "+json.dumps(r("time_use.csv"))+";\nconst WORLD_MAP = "+r("ne_1.json").strip()+";\n")'
```

## Data sources

- **Where is time spent by the people around the world** (Kaggle)
- **World Happiness Report** (Kaggle)
- **Natural Earth**, Admin 0 countries at 1:110m

The two datasets are joined by matching the happiness data's `Country or region` column to the time-use data's `Country` column. Only countries present in both appear on the map and scatterplot.

## Findings

The visualization prompts questions about work-life balance and how culture and geography shape what people prioritize. Some time-use categories show visible correlations with happiness metrics. For example, countries that spend more time shopping tend to have a lower happiness rank. See [`p2.pdf`](p2.pdf) for the full write-up.

## Team

- **Keti Sulamanidze**: found the datasets and sketched early designs; built the scatterplot with updating axes and axis buttons
- **Jasmine Pearson**: wrote the final report (data description, design rationale, story); gathered peer feedback in class
- **Serafinn Urmaza**: designed the UI, integrated the map JSON, debugged the JavaScript, and wrote the CSS styling

## Built with

[D3.js v7](https://d3js.org/) · [TopoJSON](https://github.com/topojson/topojson) · HTML/CSS

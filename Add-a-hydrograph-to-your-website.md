It's easy to add the same interactive stream hydrographs used in HydroCloud in your own website. The graphs all use javascript and the [D3](https://d3js.org/) library. 

**How to use:**
1) Include d3 and this file in the header.
```html
<script src="lib/d3/d3.min.js"></script>
<script src="src/graph-scatterChart.js"></script>
```

2) Create a `<div>` element in your html to place the chart inside. You can set its size here, or programmatically.
```html
<div id="graphDiv"></div>
```

3) In a script, select the div and assign a reference to it.
```javascript
var graphDiv = d3.select("#graph_div");
```

4) Create an instance of the scatterChart
```javascript
var myChart = scatterChart();
```

5) Create your dataset. It should be an array of timeseries. Each timeseries should be an array of measurements. Each measurement should be an array with a Date object and the stream discharge.
```javascript
var time = new Date(2017, 0, 1);
var discharge = 45.1;
var meas = [time, discharge];
var timeseries = [meas, meas, meas, meas];
var dataset = [timeseries, timeseries];
var myData = [[[time, 45], [time.setDate(time.getDate()+1, 32], [time.setDate(time.getDate()+2, 87], [time.setDate(time.getDate()+3, 95]]];
```

5) Assign some data to your div using the datum method if you plan to have a static graph.
```javascript
graphDiv.datum(myData);
```

6) Call the graph function on the div. It will return a chart object that you can modify later on.
```javascript
graphDiv.call(myChart);
```

  Take a look at [example-hydrograph.html](http://mroberge.github.io/HydroCloud/example-hydrograph.html) for a working copy!
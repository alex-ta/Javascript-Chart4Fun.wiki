Welcome to the Javascript-Chart4Fun wiki!

Creating the Chart:

`var data = new ChartDataObject();`

`var conf = new ChartConfig();`

`conf.chartId = "canvas";`

`data.chartTitleY = "Title y"`

`data.chartTitleX = "Title x"`

`data.add(0,1,1);`

`data.add(0,3,1);`

`data.add(0,5,1);`

`data.add(0,7,5);`

`data.add(0,9,1);`

`data.add(1,1,2);`

`data.add(1,3,2);`

`data.add(1,5,2);`

`data.add(1,7,7);`

`data.add(1,9,2);`

`data.add(1,40,2);`

//`data.legendSize = 20;`

`var chart = new Chart(conf,data);`

`chart.draw();`

`chart.drawLegend();`
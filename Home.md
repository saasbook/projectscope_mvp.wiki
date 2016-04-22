# General Metric to Visualization Overview

* Each `Project` has a metric model
* The model stores data relevant to the visualization
* The routes for the models are nested under `projects`
* When the `ProjectsController#index` method gets called, we iterate through all the `Projects` and check the state of their respective metric models. If the model is empty, the model's `get_data` method is called.
* When the projects/index view is loaded the following things happen:
    * The view in views/projects/index.html.haml is drawn with a table of projects and graphics. The `td` element containing the metric graphic will have the following members:
        * A `div` of class `hidden` with id `projectID-metric-name-link` which contains the URL to get the metric data from our database in JSON format
        * A `div` with id `projectID-metric-name` that will contain the [Google Chart](https://developers.google.com/chart/interactive/docs/quick_start) corresponding to this metric
    * All the JavaScript files are loaded
    * The `generateGraphics` function in the generate_graphics.js file is run, iterating through each row of the projects table, and calling the respective metric graphic functions
    * For each metric graphic the following things are done:
        * A `MetricGraphic` object, described by the corresponding metric_graphic.js file, is created with the following attributes
            * `projectID`
            * `metricURL` which is the ProjectScope API call to get the data concerning the metric from our database in JSON format. Found in the `#projectID-metric-name-link` element of the projects/index view
        * The `metricGraphic`'s `getMetricNameData` function is called to make and ajax call on the `metricURL` and get the metric's `jsonData`. The callback to this ajax call is `showMetricNameGraphic`
        * The `showMetricNameGraphic` function is called when the ajax call returns with the `jsonData` of the metric. It then uses [Google Charts](https://developers.google.com/chart/interactive/docs/quick_start) to draw the graphic.
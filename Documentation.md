When creating a SlimGrid, nearly every public function returns the SlimGrid object, thus nearly every function is chainable (there are few exceptions).

_Note that the grid will not attempt to render on the page until the <b>render</b> function is explicitly called._

## Create an Instance

```javascript
    var grid = SlimGrid();
```

## Public Functions

grid.<b>container</b>(<i>$container</i>)

>`$container` - jQuery div reference

Set the jQuery container reference of where the SlimGrid will reside.

grid.<b>height</b>(<i>height</i>)

>`height` - Defaults to 600 (px)

grid.<b>primaryKey</b>(<i>key</i>)

>`key` - Defaults to 'id'

Set a string reference to the column that has your primary key.

grid.<b>autoIncrement</b>(<i>auto</i>)

>`auto` - Defaults to false

If you **don't have a primary key**, set this to **true** and SlimGrid will generate a key for you.

grid.<b>copyOut</b>(<i>enabled</i>)

>`enabled` - Defaults to false

If true, the user is able to select cells/rows and use `CTRL+C` to copy data out of the grid onto the their clipboard.

grid.<b>downloadable</b>(<i>enabled</i>)

>`enabled` - Defaults to true

**NOTE:** Only available in modern browsers with `createObjectURL` functionality.

If true, a CSV file download link is provided at the bottom of the grid. This allows users to take the grid's entire dataset to Excel, so they choose.

grid.<b>showColumnpicker</b>(<i>show</i>)

>`show` - Defaults to false

If true, adds SlickGrid column picker ability to the grid - [Example](http://mleibman.github.io/SlickGrid/examples/example4-model.html)

grid.<b>showHeaderFilter</b>(<i>show</i>)

>`show` - Defaults to true

If true, adds [ext.headerfilter.js plugin created by danny-sg](https://github.com/danny-sg/slickgrid-spreadsheet-plugins)

grid.<b>selectionModel</b>(<i>model</i>)

>`model` - Defaults to "row"

A string reference to a SlickGrid selection model. Currently only "cell" and "row" are available. This will likely be updated in the future to accept an actual SlickGrid selection model, rather than a string.

grid.<b>cellFormatter</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.cellFormatter(function (row, cell, value, columnDef, dataContext) {
    // Format the cell to have red text
    if (columnDef['id'] == 'COLUMN_NAME'){
        return "<span style='color: #d62728'>" + value + "</span>";
    }

    // Otherwise, don't format cell and just return the value
    return value;
});

```

grid.<b>columnFormatter</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.columnFormatter(function (key, column) {
    // If column matches, update its width property
    // Set width to 400px
    if (key == 'COLUMN_NAME') column['width'] = 400;
    // Hide entire column from user
    if (key == 'COLUMN_NAME2') column['hidden'] = true;

    // Return column with any changes made
    return column;
});

```

A list of all available column properties for modification can be found in the [SlickGrid Column Option](https://github.com/mleibman/SlickGrid/wiki/Column-Options) documentation. SlimGrid adds the `hidden` property as an extra convenience.

grid.<b>slickgridOptions</b>(<i>options</i>)

>`options` - Any grid options available for SlickGrid

A list of all available slickgrid options can be found in the [Slickgrid Grid Options](https://github.com/mleibman/SlickGrid/wiki/Grid-Options) documentation.

grid.<b>ajaxOptions</b>(<i>options</i>)

>`options` - jQuery Ajax options

If data is not passed to the `render` function, SlimGrid will check ajaxOptions for a remote url. If its not provided the render will fail, ultimately calling the `onRenderFail` event.

All available ajax options can be found in the [jQuery Ajax](http://api.jquery.com/jquery.ajax/) documentation

grid.<b>beforeRender</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
    grid.beforeRender(function (data) {
        // Modify the data before the grid is rendered
        data.forEach(function (item) {
            item['TIMESTAMP'] = new Date(item['TIMESTAMP']).getMonth();
        });

        return data;
    });
```

grid.<b>afterRender</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
    grid.afterRender(function (data, gridview) {
        // Do something after the grid is rendered on screen
        // gridview is the SlickGrid grid object
        
        renderCharts(data);
    });
```

grid.<b>render</b>(<i>[data]</i>)

>`data` - Optional

This function will officially begin the render of the grid on the page.

If `data` parameter **is** passed, it will be applied directly to the grid and not attempt a remote data retrieval.

If `data` parameter **is not** passed, SlimGrid will assume you are trying to pull in data via a remote source.
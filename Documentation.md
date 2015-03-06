# Create an Instance

```javascript
var grid = SlimGrid();
```

# Public Functions

Note that most public functions for SlimGrid are a combined `getter` and `setter`. This allows nearly every function to be chainable (though there are few exceptions).

**Example:**
```javascript
// Getter
var $container = grid.container();
// Setter
grid.container($('body'));
```

## Chainable

_The grid will not attempt to render on the page until the <b>render</b> function is explicitly called!_

grid.<b>container</b>(<i>$container</i>)

>`$container` - jQuery div reference

Set the jQuery container reference of where the SlimGrid will reside.

grid.<b>height</b>(<i>height</i>)

>`height` - Defaults to 600 (px)

grid.<b>primaryKey</b>(<i>key</i>)

>`key` - Defaults to "id"

Set a string reference to the column that has your primary key.

grid.<b>columns</b>(<i>[columns]</i>)

>`columns` - Optional to explicitly set columns

```javascript
// Getter
var columns = grid.columns();
// Setter
grid.columns(['id', 'user', 'state', 'city']);
```

This is **not required** when creating a SlimGrid. SlimGrid will automatically use columns retrieved from any data set it receives. If you don't pass the `columns` parameter to this function, it will simply return an array of the columns of the grid.

grid.<b>autoIncrement</b>(<i>auto</i>)

>`auto` - Defaults to false

If you **don't have a primary key**, set this to **true** and SlimGrid will generate a unique key for you.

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

grid.<b>selectionModel</b>(<i>selectionModel</i>)

>`selectionModel` - Defaults to a Slick.RowSelectionModel

SlimGrid has the standard `Slick.CellSelectionModel` and `Slick.RowSelectionModel` available out of the box. Others may be customized according to the [SlickGrid Selection Model](https://github.com/mleibman/SlickGrid/wiki/Handling-selection) documentation and added to the `slick.editors.js` file.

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

grid.<b>rowFormatter</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.rowFormatter(function (row, dataview) {
    // Apply CSS to an entire row
    row['cssClasses'] = 'row-background-color row-text-color';

    return row;
});
```

A list of all row properties available for modification can be found in the [SlickGrid Item Metadata](https://github.com/mleibman/SlickGrid/wiki/Providing-data-to-the-grid) documentation.

grid.<b>slickgridOptions</b>(<i>options</i>)

>`options` - Any grid options available for SlickGrid

A list of all available SlickGrid options can be found in the [SlickGrid Grid Options](https://github.com/mleibman/SlickGrid/wiki/Grid-Options) documentation.

grid.<b>ajaxOptions</b>(<i>options</i>)

>`options` - jQuery Ajax options

If data is not passed to the `render` function, SlimGrid will check ajaxOptions for a remote url. If its not provided the render will fail, ultimately calling the `onRenderFail` event.

All available ajax options can be found in the [jQuery Ajax](http://api.jquery.com/jquery.ajax/) documentation

grid.<b>contextMenu</b>(<i>$contextMenu</i>)

>`$contextMenu` - jQuery reference of what element will be your context menu

Required if you want a custom context menu to display when a user right-clicks on grid rows/cells.

grid.<b>loadingIndicator</b>(<i>$loadingIndicator</i>)

>`$loadingIndicator` - jQuery reference of what element will be your loading indicatior

If you want to show the user the grid is still pending data from a remote source, you can pass a jQuery reference to a loading .gif image or span element. The loading indicator will display in the bottom left of the grid, in the pager. _This will be updated in the future to allow more customized loading indicators. Right now it's pretty strict in what it can do..._

grid.<b>addRow</b>(<i>row</i>)

>`row` - Object with key/value for each column in the grid

```javascript
// Adds a single row to the top of the dataset
// This may be removed in favor of addRows function...
// In the future add the ability to pass at what index
// you want the row added. Maybe even option for before/after
// a certain primaryKey or index
var row = { id: 290, state: "Texas", city: "Austin", road: "I-35" };
grid.addRow(row);
```

grid.<b>addRows</b>(<i>rows</i>)

>`rows` - An array of row objects

```javascript
// Adds a multiple rows to the top of the dataset
var row = [
    { id: 290, state: "Texas", city: "Austin", road: "I-35" },
    { id: 291, state: "Texas", city: "Dallas", road: "360" }
];
grid.addRows(rows);
```

grid.<b>updateRow</b>(<i>rowId</i>, <i>row</i>)

>`rowId` - Primary key value of the row in the grid you want to update

>`row` - Object with key/value for each column in the grid

```javascript
// Finds row in the grid by primary key
// and updates it with the passed row object
// This will eventually be updated to only need to pass the row...
var pk = 291;
var row = { id: 291, state: "Texas", city: "Dallas", road: "360" };

grid.updateRow(pk, row);
```

grid.<b>updateRows</b>(<i>pkColumn</i>, <i>rows</i>)

>`pkColumn` - String reference to primary key column

>`rows` - An array of row objects

```javascript
// This will eventually be updated to only need to pass the row...
var pkColumn = "PK_COLUMN_ID";
var rows = [
    { id: 291, state: "Texas", city: "Austin", road: "I-35" },
    { id: 292, state: "Texas", city: "Dallas", road: "360" }
];

grid.updateRows(pkColumn, rows );
```

### Events

grid.<b>onContextMenu</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.onContextMenu(function (e, cell, gridview) {
    // Do something right as the context menu displays
    // In this case, we just select the row the user right-clicked
    gridview.setSelectedRows([cell.row]);
});
```

grid.<b>onContextMenuClick</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.onContextMenuClick(function (e, selectedData) {
    // Grab the first row of data
    var firstRow = selectedData[0];
    // If the target element selected has this id
    // Call a function to display the first row
    if ($(e.target).attr('id') == 'display-data') {
        displayData(firstRow);
    }
});
```

grid.<b>onDataviewUpdate</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.onDataviewUpdate(function (e, args, gridview) {
    // If any data is added/removed from the grid
    // This event will be called
});
```

grid.<b>beforeRender</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.beforeRender(function (data) {
    // Create a new column called 'MONTH'
    data.forEach(function (item) {
       item['MONTH'] = new Date(item['TIMESTAMP']).getMonth();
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

grid.<b>resize</b>(<i></i>)

Calls the Slickgrid `.resizeCanvas()` and `.invalidate()` functions to update the grid's width. If the grid hasn't been rendered yet, this will do nothing.

grid.<b>render</b>(<i>[data]</i>)

>`data` - Optional array

This function will officially begin the render of the grid on the page. If the grid already exists, this function will update the grid with new data.

If `data` parameter **is** passed, it will be applied directly to the grid and not attempt a remote data retrieval.

If `data` parameter **is not** passed, SlimGrid will assume you are trying to pull in data via a remote source.

## Not Chainable

grid.<b>getData</b>(<i></i>)

>`returns` - An array of all the data in the grid whether it's filtered or not

grid.<b>getFilteredData</b>(<i></i>)

>`returns` - An array of the data filtered by any input filters applied to the grid

grid.<b>rowIdExists</b>(<i>rowId</i>)

>`rowId` - Primary key value of the row you are checking for

>`returns` - True if the row exists, false otherwise

grid.<b>getSelectedRows</b>(<i></i>)

>`returns` - An array of all selected rows' data

grid.<b>exists</b>(<i></i>)

>`returns` - True if the grid is rendered on the page, false otherwise
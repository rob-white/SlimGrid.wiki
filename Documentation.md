# Create an Instance

```javascript
var grid = new SlimGrid();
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

grid.<b>columns</b>(<i>[columns]</i>)

>`columns` - Optional to explicitly set columns

```javascript
// Getter
var columns = grid.columns();
// Setter
var columns = [
    { id: 0, name: 'column1', field: 0 },
    { id: 1, name: 'column2', field: 1 },
    { id: 2, name: 'column3', field: 2 }
];
grid.columns(columns);
```

This is **not required** when creating a SlimGrid. SlimGrid will automatically use columns retrieved from any data set it receives. If you don't pass the `columns` parameter to this function, it will simply return an array of the columns of the grid.

grid.<b>selectionModel</b>(<i>selectionModel</i>)

>`selectionModel` - Defaults to a Slick.RowSelectionModel

SlimGrid has the standard `Slick.CellSelectionModel` and `Slick.RowSelectionModel` available out of the box. Others may be customized according to the [SlickGrid Selection Model](https://github.com/mleibman/SlickGrid/wiki/Handling-selection) documentation and added to the `slick.editors.js` file.

grid.<b>columnOptions</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.columnOptions(function (key, column) {
    
    column['formatter'] = function (row, cell, value, columnDef, dataContext) {
        return value;
    };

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

grid.<b>gridOptions</b>(<i>options</i>)

>`options` - Any grid options available for SlickGrid/SlimGrid

A list of all available SlickGrid options can be found in the [SlickGrid Grid Options](https://github.com/mleibman/SlickGrid/wiki/Grid-Options) documentation.

A list of all available SlimGrid options can be found in the SlimGrid Grid Options documentation.

grid.<b>contextMenu</b>(<i>$contextMenu</i>)

>`$contextMenu` - jQuery reference of what element will be your context menu

Required if you want a custom context menu to display when a user right-clicks on grid rows/cells.

grid.<b>loadingIndicator</b>(<i>$loadingIndicator</i>)

>`$loadingIndicator` - jQuery reference of what element will be your loading indicatior

If you want to show the user the grid is still pending data from a remote source, you can pass a jQuery reference to a loading .gif image or span element. The loading indicator will display in the bottom left of the grid, in the pager. _This will be updated in the future to allow more customized loading indicators. Right now it's pretty strict in what it can do..._

grid.<b>addRows</b>(<i>rows</i>)

>`rows` - An array of row objects

```javascript
// Adds a multiple rows to the top of the dataset
var rows = [
    { id: 290, state: "Texas", city: "Austin", road: "I-35" },
    { id: 291, state: "Texas", city: "Dallas", road: "360" }
];
grid.addRows(rows);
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

grid.<b>resize</b>(<i></i>)

Calls the Slickgrid `.resizeCanvas()` and `.invalidate()` functions to update the grid's width. If the grid hasn't been rendered yet, this will do nothing.

grid.<b>filter</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.filter(function(item){
    if (!item['show']) {
        return false;
    }
    
    return true;
});
```

For each item in the data of the grid, any filters in the callback will be run.

grid.<b>grouping</b>(<i>array</i>)

>`array` - An array of 1 or more groupings

```javascript
grid.grouping([
    {
        getter: "duration",
        formatter :function (g) {
            return "Duration:  " + g.value + "  <span style='color:green'>(" + g.count + " items</span>";
        },
        aggregators: [
            new Slick.Data.Aggregators.Sum("duration"),
            new Slick.Data.Aggregators.Sum("cost")
        ],
        aggregateCollapsed: true,
        lazyTotalsCalculation: true
    }
]);
```

If you want to remove a grouping, passing an empty array will suffice.

grid.<b>plugins</b>(<i>callback</i>)

>`callback` - Callback function with params

```javascript
grid.plugins(function(gridview){
    // Create an instance of the RowMoveManager plugin
    var moveRowsPlugin = new Slick.RowMoveManager();
    // Apply any events available to that plugin (if you want)
    moveRowsPlugin.onBeforeMoveRows.subscribe(function (e, data) {
    
    });
    // Return either a single plugin or an array of plugins to be registered
    // eg. return [moveRowsPlugin, ...];
    return moveRowsPlugin;
});
```

Allows you to attach any plugins into the grid that aren't already included with SlimGrid.

grid.<b>render</b>(<i>[data]</i>)

>`data` - Optional array

This function will officially begin the render of the grid on the page. If the grid already exists, this function will update the grid with new data.

If `data` parameter **is** passed, it will be applied directly to the grid and not attempt a remote data retrieval.

If `data` parameter **is not** passed, SlimGrid will assume you are trying to pull in data via a remote source.


### Events

Events are applied to the grid in the following way:

```javascript
grid.events(function(events){
    events.onContextMenu = function(e, args, cell, gridview){
        // Do something when the context menu shows
    };
    events.onContextMenuClick = function(e, selectedData){
        // Do something on context menu click
    };

    return events;
});
```

Nearly all events available to SlickGrid are implemented in SlimGrid. Documentation on SlickGrid events can be found [here](https://github.com/mleibman/SlickGrid/wiki/Grid-Events).

Documentation for SlimGrid specific events can be found below:

events.<b>onContextMenu</b>

```javascript
events.onContextMenu = function (e, args, cell, gridview) {
    // Do something right as the context menu displays
    // In this case, we just select the row the user right-clicked
    gridview.setSelectedRows([cell.row]);
};
```

events.<b>onContextMenuClick</b>

```javascript
events.onContextMenuClick = function (e, selectedData) {
    // Grab the first row of data
    var firstRow = selectedData[0];
    // If the target element selected has this id
    // Call a function to display the first row
    if ($(e.target).attr('id') == 'display-data') {
        displayData(firstRow);
    }
};
```

events.<b>onDataviewUpdate</b>

```javascript
events.onDataviewUpdate = function (e, args, gridview) {
    // If any data is added/removed from the grid
    // This event will be called
};
```

events.<b>beforeRender</b>

```javascript
events.beforeRender = function (data) {
    // Create a new column called 'MONTH'
    data.forEach(function (item) {
       item['MONTH'] = new Date(item['TIMESTAMP']).getMonth();
    });

    return data;
};
```

grid.<b>afterRender</b>

```javascript
events.afterRender = function (data, gridview) {
    // Do something after the grid is rendered on screen
    // gridview is the SlickGrid grid object
        
    renderCharts(data);
};
```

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
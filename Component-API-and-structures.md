## Props
| Name  | Type | Description  |Default |
|---|---|---|---|
| actions  | Array  | A array of actions that displays for each of row data| [] |
|  cols | Array  | A array of cols of data  |*Required*|
|  items |  Array | A array of items of list  |*Required*|
|  i18n | Object  |  Object with fields of translate some things |{}|
|  date | Number  | The timestamp for dataset component  |0|
|  filter | String  |  Init text for filter input |''|
| mode |  Number |  Inverted mode. Color is applied to background instead. |0|
| viewConfig |  Object |  Config for view of component |{ needShowFilter: false,needShowMode: false,needShowPageScroll: '',needShowDate: false,needShowEtc: false}|
| colsConfigurator |  String |  String that displays where need show control of configurator of cols. Can be a 'header', 'toolbar' and 'none' |'none'|
| theme |  Object |  Object of params that modifies view of component |{color: 'dark', bgColor: 'white', controlsInverted: false, contentInverted: false}|
| itemHeight |  Number |  Height of list item |19|

## Action
````javascript
action = {
    icon: 'add',
    label: 'add',
    classes: 'text-grey-3',
    type: 'add'
}

````
## Col
````javascript
col = {
    name: 'param#1',
    width: 150,
    display: true
}

````
## Item
````javascript
item = {
    'param#1': 'param#1',
    'param#2': 'param#2',
    'param#3': 'param#2',
    timestamp: 1509494400000
}

````

## Theme
````javascript
theme = {
    color: 'white', // color of controls
    bgColor: 'dark', // background of controls
    contentInverted: true, // flag state of invert of content
    controlsInverted: true, // flag state of invert of controls
    headerShow: true // flag need show header
}

````

## viewConfig
````javascript
config = {
    needShowMode: false, // Flag that displays need show mode control or not
    needShowFilter: false, // Flag that displays need filter input or not
    needShowPageScroll: '', // String that displays which controls scroll by limit is needed show. Example: 'right left'
    needShowEtc: false // Flag that displays need show field etc in list items or not
    needShowDate: false // Flag that displays need show date-set or not. It can be an Object: {prev: false, next: false}
}

````

## Events
| Name  |  Description  | Payload |
|---|---|---|
|change:filter| Handling change of filter| 'new_filter'|
|update:cols|Handling change settings of cols |[{col},{col}]|
|change:mode|Handling change mode |current mode|
|action|Handling click by icon one of action |{index, type, content}|
|change:pagination-prev|Handling click by control for scroll by limit (previous *limit* items)  |*Empty*|
|change:pagination-next|Handling click by control for scroll by limit (next *limit* items)  |*Empty*|
|change:date-prev|Handling click by control for change current date for previous day  |*Empty*|
|change:date-next|Handling click by control for change current date for next day  |*Empty*|
|change:date|Handling click by control for change current in dateset-component  |timestamp of start picked day|

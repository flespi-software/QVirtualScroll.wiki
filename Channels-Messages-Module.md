Module for processing and storing messages poll from the channel
#### Fields
| Name  |  Description  | Init Value |
|---|---|---|
|active| ID of active channel| 0|
|messages| Array of messages by channel| []|
|filter| Filter string| ''|
|mode| Mode of module(Real-Time or History)| null|
|from| 'from' time limit| 0|
|limit| Limit count of messages| 1000|
|cols| Array of fields by settings of logs| []|
#### Actions
| Name  |  Description  | Payload |
|---|---|---|
|getCols| Retrieving and saving a list of all message fields| *Empty*|
|get| Retrieving and saving a list of all message| preaction: { name: preactionName, payload: preactionPayload }|
|pollingGet| Retrieving and saving a list of all messages by long-polling| *Empty*|
#### Mutations
| Name  |  Description  | Payload |
|---|---|---|
|setMessages| Saving a list of message| array_of_messages|
|clearMessages| Clearing a list of all message| *Empty*|
|setLimit| Setting a limit count of messages| limit|
|setFilter| Setting a filter string| filter_string|
|setMode| Setting a mode of module(Real-Time or History)| mode(0-History, 1- Real-Time)|
|setFrom| Setting a 'from' time limit| timestamp|
|clear| Clearing state of module| *Empty*|
|setActive| Setting a active channel id | id|
|setCols| Setting a array of fields by settings of logs | cols: [{name: 'field_name',width: 85,display: true,description: 'Description current field'}...]|

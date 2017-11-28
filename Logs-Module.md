Module for processing and storing log messages from the channel
#### Fields
| Name  |  Description  | Init Value |
|---|---|---|
|origin| origin of active instanse| ''|
|messages| Array of messages by channel| []|
|filter| Filter string| ''|
|mode| Mode of module(Real-Time or History)| null|
|from| 'from' time limit| 0|
|to| 'to' time limit| 0|
|limit| Limit count of messages| 1000|
|cols| Array of fields by settings of logs| []|
|delay| delay of polling request| 2000|
#### Actions
| Name  |  Description  | Payload |
|---|---|---|
|getCols| Retrieving and saving a list of all message fields| *Empty*|
|get| Retrieving and saving a list of all message| preaction: { name: preactionName, payload: preactionPayload }|
|pollingGet| Retrieving and saving a list of all messages by polling| *Empty*|
#### Mutations
| Name  |  Description  | Payload |
|---|---|---|
|setMessages| Saving a list of message| array_of_messages|
|clearMessages| Clearing a list of all message| *Empty*|
|setLimit| Setting a limit count of messages| limit|
|setDelay| Setting a delay of polling requests| delay|
|setFilter| Setting a filter string| filter_string|
|setMode| Setting a mode of module(Real-Time or History)| mode(0-History, 1- Real-Time)|
|setDate| Setting a 'from' and 'to' time limit of time| timestamp|
|dateNext| Setting a 'from' and 'to' time limit of next day| *Empty*|
|datePrev| Setting a 'from' and 'to' time limit of previous day| *Empty*|
|paginationPrev| Setting a 'from' and 'to' time limit of previous page of messages by limit| timestamp_of_first_message|
|paginationNext| Setting a 'from' and 'to' time limit of next page of messages by limit| timestamp_of_last_message|
|setFrom| Setting a 'from' time limit| timestamp|
|setTo| Setting a 'to' time limit| timestamp|
|clearTimer| Killing interval of pollingGet action| *Empty*|
|setReverse| Setting a flag 'reverse'| reverse_flag|
|clear| Clearing state of module| *Empty*|
|setOrigin| Setting a origin | string_of_origin|
|setCols| Setting a array of fields by settings of logs | cols: [{name: 'field_name',width: 85,display: true,description: 'Description current field'}...]|

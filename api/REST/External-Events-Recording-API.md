* [External Event JSON object definition](#External-Event-JSON)
* [Send event](#send-event)
* [Send many events](#send-many-events)

## External Event JSON

* `system` : string - name of the application sending the event.
* `name` : string - name of the event.
* `data` : JSON object (optional) - data specifying the event. 
* `timestamp` : long (optional) - timestamp when the event occurred in milliseconds from the epoch (01/01/1970 00:00:00). If not specified, timestamp when the event was received by the UXC is used. 
* `validTill` : long (optional) - timestamp of the end of validity of the event.

## Send event

**POST** `/api/event/`

Records new external event.

### Request

* Parameters: None.
* Body: [ExternalEvent](#External-Event-JSON).

### Response

Empty.

### Examples

```
$ curl -X POST \ 
       -H 'Content-Type: application/json' \
       --data '{ /* External Event JSON */ }' \ 
       http://localhost:55555/api/event
```

## Send many events

**POST** `/api/event/many` 

Records array of external events.

### Request

* Parameters: None.
* Body: [ExternalEvent](#External-Event-JSON)[] - array of external events.

### Response

Empty.

### Examples

```
$ curl -X POST \ 
       -H 'Content-Type: application/json' \
       --data '[ { /* External Event JSON */ }, ... ]' \ 
       http://localhost:55555/api/event/many
```

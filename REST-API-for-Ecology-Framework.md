**Welcome!**


### REST API for QoS Settings in [of12softswitch](https://github.com/CPqD/of12softswitch) and [ofsoftswitch13](https://github.com/CPqD/ofsoftswitch13)

to run the module: ryu-manager ryu/app/rest_qos_ss.py ryu/app/qos_simple_switch_12.py ryu/app/rest_conf_switch.py


## `PUT conf/switches/{SWITCH_ID}/unix_socket`

Set the switch address

### Example Request

```bash
curl -X PUT -d '"/tmp/s1"' http://localhost:8080/v1.0/conf/switches/0000000000000001/unix_socket 
```

### Example Response
```json

```



## `POST qos/queue/{SWITCH_ID}`

Set QoS settings with data : port-name, queues: min-rate:

### Example Request

```bash
curl -X POST -d '{"port_name": "1", "queues": [{"id": "1", "min_rate":"50"},{"id":"2", "min_rate": "50"}]}' \
 http://localhost:8080/qos/queue/0000000000000001
```

### Example Response
```json
[
    {
        "switch_id": "0000000000000001",
        "command_result": {
            "result": "success",
            "details": {
                "1": {
                    "config": {
                        "min-rate": "50",
                        "id": "1"
                    }
                },
                "2": {
                    "config": {
                        "min-rate": "20",
                        "id": "2"
                    }
                }
            }
        }
    }
]

```




## `GET qos/queue/{SWITCH_ID}`

Get all queues settings in the switch

### Example Request

```bash
curl -X GET http://localhost:8080/qos/queue/0000000000000001
```

### Example Response
```json
[
    {
        "switch_id": "0000000000000001",
        "command_result": {
            "result": "success",
            "details": [
                {
                    "queues": [
                        {
                            "min_rate": "50",
                            "queue_id": "1"
                        },
                        {
                            "min_rate": "20",
                            "queue_id": "2"
                        }
                    ],
                    "port_name": "1"
                }
            ]
        }
    }
]
```






## `DELETE qos/queue/{SWITCH_ID}`

Delete all queues settings in the switch

### Example Request

```bash
curl -X DELETE http://localhost:8080/qos/queue/0000000000000001
```

### Example Response
```json
[
    {
        "switch_id": "0000000000000001",
        "command_result": "success. All queues deleted"
    }
]
```




## `DELETE qos/queue/{SWITCH_ID}/{PORT}/{QUEUE_ID}`

Delete a specific queue

### Example Request

```bash
curl -X DELETE http://localhost:8080/qos/queue/0000000000000001/1/2
```

### Example Response
```json
[
    {
        "switch_id": "0000000000000001",
        "command_result": "success"
    }
]
```


The message channel uses JSON as data format to communicate. The channel can send and receive messages in both directions

# Messages 

All messages are JSON strings converted to a ByteBuffer. In Javascript this can be done using:

    data = (new TextEncoder).encode(data)


### Handshake Request:

    {
        "type":"Handshake",
        "version":"messageV1",
        "id":"0ab125e2-6eee-4687-a2f4-5cfb347f0643",
        "cv":""
    }

### Handshake Response:

    {
        "type":"HandshakeAck",
        "version":"messageV1",
        "id":"0ab125e2-6eee-4687-a2f4-5cfb347f0643",
        "cv":""
    }

## Custom UI Setup

The message channel allows the stream to have custom UI control for Xbox dialogs.

### Setup Custom UI Request

    {
        "type": "Message",
        "content": {
            "version": [0,1,0],
            "systemUis":[10,19,31,27,32]
        },
        "id": "41f93d5a-900f-4d33-b7a1-2d4ca6747072",
        "target": "/streaming/systemUi/configuration",
        "cv": ""
    }
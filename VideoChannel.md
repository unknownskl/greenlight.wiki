The Video channel only receives data and does not send data to this channel.

## Packet format

| Name | Type | Description |
| ------------- | ------------- | ----- |
| Frame ID | UInt32  (4bytes) | Video Frame ID |
| Timestamp | UInt32  (4bytes) | Timestamp of the video frame |
| Frame size | UInt32  (4bytes) | Length of the frame |
| Frame Offset | UInt32  (4bytes) | Frame Offset |
| Server Data Key | UInt32  (4bytes) | Need to be saved for sending video confirmation packets back via the `input` channel |
| Frame Data | Bytes (? bytes) | Rest of the packet is the Video frame data |
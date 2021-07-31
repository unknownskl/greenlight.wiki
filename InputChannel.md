The input channel controls the user input and frame confirmation. As far it is known we only send messages to this channel.

The input channel supports gamepad input, keyboard input and mouse input. Next to the user input, the video frames are confirmed in metadata frames.

## Client Metadata report

### Request metadata

`Total length: 5 bytes`

| Name | Type | Description |
|------|------|-------------|
| Packet type | Uint8 | value is 8 for ClientMetadata (needed to get screensizes (Needed for metadata frame confirmation) |
| Sequence num | Uint32 | Incrementing num |

## Input send packet

### Packet Header

`Total length: 5 bytes`

| Name | Type | Description |
|------|------|-------------|
| Packet type | Uint8 | Bitwise: 1: Metadata, 2: GamepadReport, 4: Pointer, 8: ClientMetadata, 16: ServerMetadata, 32: Mouse |
| Sequence num | Uint32 | Incrementing num |

### Metadata Headers

First it writes the total number of metadata headers to expect.

`Total length: 1 bytes`

| Name | Type | Description |
|------|------|-------------|
| Count metadata frames | Uint8 | Number of metadata frames |

For every frame you have to confirm you have to generate the data for. Recommended is not to put more then 30 frames in one packet.

`Total length: 28 bytes`

| Name | Type | Description |
|------|------|-------------|
| Server data key | Uint32 | Server data key value of the received video packet |
| Video frame arrival time in ms | Uint32 | Arrival time of the video packet in ms |
| Video frame render submit time in ms | Uint32 | Render submit time of the video packet in ms |
| Video frame decoded submit time in ms | Uint32 | Video decoded time of the video packet in ms |
| Video frame render time in ms | Uint32 | Render time of the video packet in ms |
| Packet prepare time in ms | Uint32 | Packet prepare time in ms |
| Packet send time in mms | Uint32 | Packet send time in ms |


### Gamepad Headers

First it writes the total number of gamepad headers to expect.

`Total length: 1 bytes`

| Name | Type | Description |
|------|------|-------------|
| Count gamepad frames | Uint8 | Number of gamepad frames |

For every frame you have to confirm you have to generate the data for. Recommended is not to put more then 30 frames in one packet.

`Total length: 28 bytes`

| Name | Type | Description |
|------|------|-------------|
| Server data key | Uint32 | Server data key value of the received video packet |
| Video frame arrival time in ms | Uint32 | Arrival time of the video packet in ms |
| Video frame render submit time in ms | Uint32 | Render submit time of the video packet in ms |
| Video frame decoded submit time in ms | Uint32 | Video decoded time of the video packet in ms |
| Video frame render time in ms | Uint32 | Render time of the video packet in ms |
| Packet prepare time in ms | Uint32 | Packet prepare time in ms |
| Packet send time in mms | Uint32 | Packet send time in ms |
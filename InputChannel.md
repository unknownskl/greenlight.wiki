The input channel controls the user input and frame confirmation. As far it is known we only send messages to this channel.

The input channel supports gamepad input, keyboard input and mouse input. Next to the user input, the video frames are confirmed in metadata frames.

## Packet Header

`Total length: 5 bytes`

| Name | Type | Description |
|------|------|-------------|
| Packet type | Uint8 | value is 8 for ClientMetadata (needed to get screensizes (Needed for frame confirmation) |
| Sequence num | Uint32 | Incrementing num |

## Metadata Headers

For every frame you have to confirm you have to generate a header for. Recommended is not to put more then 30 frames in one packet.

| Name | Type | Description |
|------|------|-------------|
| Packet type | Uint8 | value is 8 for report |
| Sequence num | Uint32 | Incrementing num |
| Sequence num | Uint32 | Incrementing num |


## Gamepad Headers

| Name | Type | Description |
|------|------|-------------|
| Packet type | Uint8 | value is 8 for report |
| Sequence num | Uint32 | Incrementing num |
| Sequence num | Uint32 | Incrementing num |
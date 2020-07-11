# Packet format
Packet use the following format, numeric values are little endian encoded

| Data type | Length |Purpose |
| -------- | -- |------------- |
| UINT32   | 4  | Packet size (without header length) |
| UINT32   | 4  | Packet id, basically the crc32c value of the packet name|
| Raw bytes| Packet size | Raw packet data, might be encrypted |

# Encryption
A few packet such as UserCredentialsMessage_0004 & ZoneServiceLogin are actually encrypted by the game.
The game actually use RSA as encryption, public server key is stored as DER format in the main game .pak archive (`android000.png`). The key is 2048 bits long. They use PKCS1_v1_5 instead of PKCS1_OAEP, no idea why.

# Packet content
You can easily print out packet content using the following [parser](https://github.com/Galaxy1036/Al-Proxy/tree/master/scripts/packet_parser), it's free to you to build additional definitions for packets
**Note**: Some packets do contains obfuscated string, the obfuscation is based on a simple xor of the obfuscated string and a specified seed (as INT32) before the obfuscated string length. You can find a quick implementation of it [there](https://github.com/Galaxy1036/Al-Proxy/blob/a7fed15d713bf2677a05227c659fafd87275529b/scripts/packet_parser/reader.py#L31)
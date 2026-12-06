Derive a deterministic Base64 password (BIP85 application 707764) from a HD (BIP32) private key.
```sh
$ bx bip85-base64 --help
```
```
Usage: bx bip85-base64 [-h] [--config value] [--index value] [--length
value] [HD_PRIVATE_KEY]

Info: Derive a deterministic Base64 password (BIP85 application 707764)
from a HD (BIP32) private key.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.
-l [--length]        The password length in characters, from 20 to 86,
                     defaults to 21.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/707764'/{length}'/{index}'`. The password uses the standard Base64 alphabet (RFC 4648) and is truncated to the length, without padding. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [bip85-base85](bx-bip85-base85).
### Example 1
21 characters (defaults)
```sh
$ bx bip85-base64 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
dKLoepugzdVJvdL56ogNV
```
### Example 2
32 characters, index 1
```sh
$ bx bip85-base64 -l 32 -i 1 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
MqdIdwun+OMvsKS4uXRmrn0sVxmXnuzO
```
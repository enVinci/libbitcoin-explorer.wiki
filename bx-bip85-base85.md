Derive a deterministic Base85 password (BIP85 application 707785) from a HD (BIP32) private key.
```sh
$ bx bip85-base85 --help
```
```
Usage: bx bip85-base85 [-h] [--config value] [--index value] [--length
value] [HD_PRIVATE_KEY]

Info: Derive a deterministic Base85 password (BIP85 application 707785)
from a HD (BIP32) private key.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.
-l [--length]        The password length in characters, from 10 to 80,
                     defaults to 12.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/707785'/{length}'/{index}'`. The password uses the RFC 1924 Base85 alphabet (as specified by BIP85) and is truncated to the length. Quote the password when using it in a shell. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [bip85-base64](bx-bip85-base64).
### Example 1
12 characters (defaults)
```sh
$ bx bip85-base85 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
_s`{TW89)i4`
```
### Example 2
20 characters, index 1
```sh
$ bx bip85-base85 -l 20 -i 1 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
c2HK_9Qi!gYrh=kh!|O0
```
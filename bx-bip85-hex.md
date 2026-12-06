Derive deterministic Base16 entropy (BIP85 application 128169) from a HD (BIP32) private key.
```sh
$ bx bip85-hex --help
```
```
Usage: bx bip85-hex [-h] [--bytes value] [--config value] [--index value]
[HD_PRIVATE_KEY]

Info: Derive deterministic Base16 entropy (BIP85 application 128169) from
a HD (BIP32) private key.

Options (named):

-b [--bytes]         The number of bytes, from 16 to 64, defaults to 64.
-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/128169'/{bytes}'/{index}'`. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [bip85-entropy](bx-bip85-entropy), [mnemonic-new](bx-mnemonic-new).
### Example 1
64 bytes (defaults)
```sh
$ bx bip85-hex xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
492db4698cf3b73a5a24998aa3e9d7fa96275d85724a91e71aa2d645442f878555d078fd1f1f67e368976f04137b1f7a0d19232136ca50c44614af72b5582a5c
```
### Example 2
16 bytes
```sh
$ bx bip85-hex -b 16 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
3c678a761e24067fecc41c328a3d253d
```
### Example 3
piped commands, 16 bytes as the entropy of a mnemonic
```sh
$ bx bip85-hex -b 16 -i 3 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb | bx mnemonic-new
```
```
primary leader arctic skull defense list lady raccoon eager skull guitar early
```
### Example 4
invalid size
```sh
$ bx bip85-hex -b 15 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
The number of bytes must be from 16 to 64.
```
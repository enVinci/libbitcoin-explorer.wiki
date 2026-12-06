Derive deterministic dice rolls (BIP85 application 89101) from a HD (BIP32) private key.
```sh
$ bx bip85-dice --help
```
```
Usage: bx bip85-dice [-h] [--config value] [--index value] [--rolls
value] [--sides value] [HD_PRIVATE_KEY]

Info: Derive deterministic dice rolls (BIP85 application 89101) from a HD
(BIP32) private key. Rolls are zero-indexed and comma separated.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.
-r [--rolls]         The number of rolls, from 1 to 2147483647, defaults
                     to 10.
-s [--sides]         The number of sides of the die, from 2 to
                     2147483647, defaults to 6.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/89101'/{sides}'/{rolls}'/{index}'`. The rolls are drawn from the BIP85-DRNG (SHAKE256) by rejection sampling, so they are uniform. They are zero-indexed, so a roll of `0` on a six-sided die is face 1, and printed without zero padding. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new).
### Example 1
BIP85 test vector, 10 rolls of a six-sided die (defaults)
```sh
$ bx bip85-dice xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
1,0,0,2,0,1,5,5,2,4
```
### Example 2
10 rolls of a twenty-sided die
```sh
$ bx bip85-dice -s 20 -r 10 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
18,9,12,11,1,0,4,8,12,15
```
### Example 3
invalid sides
```sh
$ bx bip85-dice -s 1 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
The number of sides must be from 2 to 2147483647.
```
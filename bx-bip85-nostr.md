Derive a deterministic Nostr private key (BIP85 application 128002) from a HD (BIP32) private key.
```sh
$ bx bip85-nostr --help
```
```
Usage: bx bip85-nostr [-h] [--config value] [--index value] [--identity
value] [HD_PRIVATE_KEY]

Info: Derive a deterministic Nostr private key (BIP85 application 128002)
from a HD (BIP32) private key. The key is encoded as a NIP-19 nsec.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The account index, at least 1, defaults to 1.
-y [--identity]      The identity index, at least 1, defaults to 1.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/128002'/{identity}'/{index}'`. Each identity is an independent and unlinkable namespace of Nostr keys, and each index (account) is a distinct key within that identity. Identity and index `0` are reserved by BIP85. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new).
### Example 1
identity 1, account 1 (defaults)
```sh
$ bx bip85-nostr xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
nsec1lahtplxlrmu852sxkrtcsn2ftdyx6ra2yy8flq8j8ltyn4hpznfq23uvqz
```
### Example 2
identity 1, account 2
```sh
$ bx bip85-nostr -i 2 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
nsec1j9mzs6yk2g5g76vrezspmdgk6p5h65vcmnuaayqst9l4uv30hfhqje0jyh
```
### Example 3
identity 2, account 1
```sh
$ bx bip85-nostr -y 2 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
nsec1lgh8ss53k87ng7arvfr89ccfpjevac6ts4n3sqekuw4zjrgzw9dsq3uelh
```
### Example 4
reserved identity
```sh
$ bx bip85-nostr -y 0 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
The identity must be from 1 to 2147483647.
```
Derive a deterministic WIF private key (BIP85 application 2) from a HD (BIP32) private key.
```sh
$ bx bip85-wif --help
```
```
Usage: bx bip85-wif [-h] [--config value] [--index value] [--version
value] [HD_PRIVATE_KEY]

Info: Derive a deterministic WIF private key (BIP85 application 2) from a
HD (BIP32) private key. The result associates with the compressed public
key format.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.
-v [--version]       The desired WIF version, defaults to 128.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/2'/{index}'`. The WIF version is not taken from the key, so a testnet WIF requires `--version 239`. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [wif-to-ec](bx-wif-to-ec), [wif-to-public](bx-wif-to-public).
### Example 1
```sh
$ bx bip85-wif xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
Kzyv4uF39d4Jrw2W7UryTHwZr1zQVNk4dAFyqE6BuMrMh1Za7uhp
```
### Example 2
piped commands
```sh
$ echo xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb | bx bip85-wif -i 1
```
```
L45nghBsnmqaGj9Vy64FCw9AyJNi6K4LUFP4r41tYHmQLEyXUkYP
```
### Example 3
testnet
```sh
$ bx bip85-wif -v 239 tprv8ZgxMBicQKsPd9R393FvRBKtvyq3RLMdkysVNFTSfpNRutEvF7Nf4YWCgmjzLeoxDKwbUrku4gFhWnAK8ZBa5kkVWSU5rjUigdBPqEuq5Ah
```
```
cRLuXpEtagka2NVmVtg6pcSdUFHp9pqkhCQSweYhQUWMwkdaaVsk
```
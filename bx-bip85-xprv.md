Derive a deterministic HD (BIP32) root private key (BIP85 application 32) from a HD (BIP32) private key.
```sh
$ bx bip85-xprv --help
```
```
Usage: bx bip85-xprv [-h] [--config value] [--index value]
[HD_PRIVATE_KEY]

Info: Derive a deterministic HD (BIP32) root private key (BIP85
application 32) from a HD (BIP32) private key. The result is tprv if the
key is tprv.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/32'/{index}'`. The derived key is a root key (depth 0) with the version of the parent key, so a tprv produces a tprv. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [hd-private](bx-hd-private), [hd-to-public](bx-hd-to-public).
### Example 1
```sh
$ bx bip85-xprv xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
xprv9s21ZrQH143K2srSbCSg4m4kLvPMzcWydgmKEnMmoZUurYuBuYG46c6P71UGXMzmriLzCCBvKQWBUv3vPB3m1SATMhp3uEjXHJ42jFg7myX
```
### Example 2
index 1
```sh
$ bx bip85-xprv -i 1 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
xprv9s21ZrQH143K38mDZkjswdWQv6DWyjWiejciPywBBZsCnZ9Vg3WCWnhkPW3rKsPT6u3MnhDn52huxjBjFES1xCzEtxTSAfQTapE7CXcbQ4b
```
### Example 3
testnet
```sh
$ bx bip85-xprv tprv8ZgxMBicQKsPd9R393FvRBKtvyq3RLMdkysVNFTSfpNRutEvF7Nf4YWCgmjzLeoxDKwbUrku4gFhWnAK8ZBa5kkVWSU5rjUigdBPqEuq5Ah
```
```
tprv8ZgxMBicQKsPdh5yFmJBEQgjf3oaE8YyyEgS7CnEHXyPe9eGtubocMTq2BdvXjP6E9smCHogUm5ywmbfWPPhpVS3tM2MZbTaCPoTB1Yq51L
```
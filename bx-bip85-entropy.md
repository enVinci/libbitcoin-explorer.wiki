Derive the 64 bytes of deterministic entropy (BIP85) of a path from a HD (BIP32) private key.
```sh
$ bx bip85-entropy --help
```
```
Usage: bx bip85-entropy [-h] [--config value] PATH [HD_PRIVATE_KEY]

Info: Derive the 64 bytes of deterministic entropy (BIP85) of a path from
a HD (BIP32) private key.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.

Arguments (positional):

PATH                 The BIP85 derivation path of hardened elements, such
                     as 0'/0' or m/83696968'/0'/0'. The m/83696968'
                     prefix is implied if not specified.
HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
This is the raw BIP85 derivation `HMAC-SHA512(key="bip-entropy-from-k", msg=k)`, where `k` is the private key at `m/83696968'/PATH`. Every path element must be hardened, marked with `'`, `h` or `H` (quote the path in the shell). The application commands derive their paths internally, so this command is only needed for applications that bx does not implement. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [bip85-hex](bx-bip85-hex).
### Example 1
BIP85 test case 1
```sh
$ bx bip85-entropy "0'/0'" xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
efecfbccffea313214232d29e71563d941229afb4338c21f9517c41aaa0d16f00b83d2a09ef747e7a64e8e2bd5a14869e693da66ce94ac2da570ab7ee48618f7
```
### Example 2
BIP85 test case 2, full path
```sh
$ bx bip85-entropy "m/83696968'/0'/1'" xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
70c6e3e8ebee8dc4c0dbba66076819bb8c09672527c4277ca8729532ad711872218f826919f6b67218adde99018a6df9095ab2b58d803b5b93ec9802085a690e
```
### Example 3
unhardened path
```sh
$ bx bip85-entropy 0/0 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
The path must consist of hardened elements less than 2147483648, such as 0'/0' or m/83696968'/0'/0'.
```
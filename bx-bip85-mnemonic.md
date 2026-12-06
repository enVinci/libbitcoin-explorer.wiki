Derive a deterministic mnemonic seed (BIP85 application 39) from a HD (BIP32) private key.
```sh
$ bx bip85-mnemonic --help
```
```
Usage: bx bip85-mnemonic [-h] [--config value] [--index value]
[--language value] [--words value] [HD_PRIVATE_KEY]

Info: Derive a deterministic mnemonic seed (BIP85 application 39) from a
HD (BIP32) private key.

Options (named):

-c [--config]        The path to the configuration settings file.
-h [--help]          Get a description and instructions for this command.
-i [--index]         The BIP85 index, defaults to 0.
-l [--language]      The language identifier of the mnemonic dictionary.
                     Options are 'en', 'es', 'fr', 'it', 'cs', 'pt',
                     'ja', 'ko', 'zh_Hans', and 'zh_Hant', defaults to
                     'en'.
-w [--words]         The number of words, one of 12, 15, 18, 21 or 24,
                     defaults to 12.

Arguments (positional):

HD_PRIVATE_KEY       The HD root private key. If not specified the key is
                     read from STDIN.
```
The path is `m/83696968'/39'/{language}'/{words}'/{index}'`. Each language and word count is a distinct derivation, so a child mnemonic must be recreated with the same `--language`, `--words` and `--index`. The examples use the root key of the [BIP85 test vectors](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#test-vectors). Never use it for funds.

See also [BIP85 Commands](BIP85-Commands), [hd-new](bx-hd-new), [mnemonic-new](bx-mnemonic-new), [mnemonic-to-seed](bx-mnemonic-to-seed).
### Example 1
12 words (defaults)
```sh
$ bx bip85-mnemonic xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
girl mad pet galaxy egg matter matrix prison refuse sense ordinary nose
```
### Example 2
24 words
```sh
$ bx bip85-mnemonic --words 24 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
puppy ocean match cereal symbol another shed magic wrap hammer bulb intact gadget divorce twin tonight reason outdoor destroy simple truth cigar social volcano
```
### Example 3
18 words, index 1
```sh
$ bx bip85-mnemonic -w 18 -i 1 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
voice image aim help source hungry ranch when typical ridge immune elbow toe purchase nurse chuckle inform news
```
### Example 4
--language es
```sh
$ bx bip85-mnemonic -l es xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
calor baúl calor afinar oro trabajo parque osezno manejar peñón pensar hierro
```
### Example 5
piped commands, from a parent BIP39 mnemonic
```sh
$ bx mnemonic-to-seed abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about | bx hd-new | bx bip85-mnemonic -w 24
```
```
stick exact spice sock filter ginger museum horse kit multiply manual wear grief demand derive alert quiz fault december lava picture immune decade jaguar
```
### Example 6
invalid word count
```sh
$ bx bip85-mnemonic -w 13 xprv9s21ZrQH143K2LBWUUQRFXhucrQqBpKdRRxNVq2zBqsx8HVqFk2uYo8kmbaLLHRdqtQpUm98uKfu3vca1LqdGhUtyoFnCNkfmXRyPXLjbKb
```
```
The number of words must be 12, 15, 18, 21 or 24.
```
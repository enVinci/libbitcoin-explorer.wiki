[BIP85](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki) (Deterministic Entropy From BIP32 Keychains) derives any number of independent secrets, such as child wallet mnemonics, keys, passwords and dice rolls, from a single HD (BIP32) root private key. A backup of the root key is a backup of every derived secret, and no derived secret reveals the root key or any other derived secret.

Each command takes the root key as an `xprv` (or testnet `tprv`), as the last argument or from STDIN. Public keys (`xpub`/`tpub`) are rejected. Every derivation path element is hardened, so each index and parameter must be less than 2147483648.

| Application | Number | Command |
|---|---|---|
| BIP39 mnemonic | 39' | [bip85-mnemonic](bx-bip85-mnemonic) |
| HD-Seed WIF | 2' | [bip85-wif](bx-bip85-wif) |
| XPRV | 32' | [bip85-xprv](bx-bip85-xprv) |
| HEX | 128169' | [bip85-hex](bx-bip85-hex) |
| PWD BASE64 | 707764' | [bip85-base64](bx-bip85-base64) |
| PWD BASE85 | 707785' | [bip85-base85](bx-bip85-base85) |
| DICE | 89101' | [bip85-dice](bx-bip85-dice) |
| Nostr | 128002' | [bip85-nostr](bx-bip85-nostr) |
| any (raw entropy) | | [bip85-entropy](bx-bip85-entropy) |

The commands implement BIP85 version 2.1.0 and reproduce all of its test vectors. The RSA and RSA-GPG applications are not implemented.

### Root Key
[hd-new](bx-hd-new) creates the root key from a BIP32 seed, which [mnemonic-to-seed](bx-mnemonic-to-seed) creates from a BIP39 mnemonic and optional passphrase.
```sh
$ bx mnemonic-to-seed abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about | bx hd-new | bx bip85-mnemonic --words 24 --index 0
```
```
stick exact spice sock filter ginger museum horse kit multiply manual wear grief demand derive alert quiz fault december lava picture immune decade jaguar
```
This version of `mnemonic-to-seed` does not normalize the words (NFKD) as BIP39 requires, so for a parent mnemonic with accented or composed characters (for example Spanish, Czech or Japanese) it produces a different seed, and so different BIP85 secrets, than other BIP39 wallets.

### Migrating From ethankosakovsky/bip85
The `bip85-cli` commands of the [Python implementation](https://github.com/ethankosakovsky/bip85) map to bx as follows.

| bip85-cli | bx |
|---|---|
| `--xprv XPRV --index I bip39 --language LANGUAGE --num-words N` | `bx bip85-mnemonic -l LANGUAGE -w N -i I XPRV` |
| `--xprv XPRV --index I wif` | `bx bip85-wif -i I XPRV` |
| `--xprv XPRV --index I hex --num-bytes N` | `bx bip85-hex -b N -i I XPRV` |
| `--xprv XPRV --index I xprv` | `bx bip85-xprv -i I XPRV` |
| `--bip39-mnemonic "WORDS" ...` | `bx mnemonic-to-seed WORDS \| bx hd-new \| bx bip85-...` |
| `--bip32-master-seed SEED ...` | `bx hd-new SEED \| bx bip85-...` |
| `--bip39-entropy ENTROPY ...` | `bx mnemonic-new ENTROPY \| bx mnemonic-to-seed \| bx hd-new \| bx bip85-...` |

The language names `english`, `japanese`, `korean`, `spanish`, `chinese_simplified`, `chinese_traditional`, `french`, `italian` and `czech` correspond to `en`, `ja`, `ko`, `es`, `zh_Hans`, `zh_Hant`, `fr`, `it` and `cs`. The `bip85-cli` output is NFKD normalized, with Japanese words separated by ideographic spaces, whereas bx outputs the words as in the BIP39 word list (as does [mnemonic-new](bx-mnemonic-new)). The mnemonics are otherwise identical.
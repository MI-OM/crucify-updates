# Nekroo site lists

This repository distributes the site lists used by the Nekroo Android app. It holds no private keys.

## Where the lists come from

Includes data from [HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists), licensed under
the GNU General Public License 3.0. A copy is in [LICENSE](LICENSE). The lists here stay under that
licence: you may use, change and share them under its terms, and nothing about the Nekroo app limits
that.

| List | Made from | Changes |
| --- | --- | --- |
| Adult and dating sites | HaGeZi `wildcard/nsfw-onlydomains.txt` | None |
| Gambling sites | HaGeZi `wildcard/gambling.medium-onlydomains.txt` | None |

Each release holds the original text files, with HaGeZi's own header showing the version and date, and
the same files wrapped in a signed package. The `payloadBase64` field of a package is the text file,
unchanged. The signature only lets the app confirm that a file came from us. The credits for the
sources behind the lists are in [NOTICE.md](NOTICE.md).

## No warranty, and no judgement

The lists come without any warranty. A site can be on a list by mistake, and being listed is not a
claim that anyone did anything wrong. Please report a wrongly listed site to the
[HaGeZi issue tracker](https://github.com/hagezi/dns-blocklists/issues), so that everyone gets the fix.

## Files in each release

- `adult-content.txt` and `gambling.txt`: the lists
- `adult-content.signed-update.json` and `gambling.signed-update.json`: the same lists, signed
- `release-key-rotation.json`: the public key that the signatures are checked against
- `LICENSE` and `NOTICE.md`

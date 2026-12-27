# Third-party data

Kenos's own code is MIT ([LICENSE](LICENSE)). The ad-blocking lists in
`Sources/Kenos/Resources/Shield/` are other people's work and keep their own licences:

| File | Made from | Licence |
|---|---|---|
| `ublock.json` | uBlock filters ([uAssets](https://github.com/uBlockOrigin/uAssets)) | GPL-3.0 |
| `ublock.json` | [EasyList and EasyPrivacy](https://easylist.to/) | GPL-3.0-or-later or CC BY-SA 3.0-or-later ([terms](https://easylist.to/pages/licence.html)) |
| `ublock.json`, `hosts.txt` | [Peter Lowe's ad server list](https://pgl.yoyo.org/adservers/) | its author's terms |

`ublock.json` is a conversion of these lists to WebKit content rules by
`scripts/ublock_to_webkit.py`; as a whole it is under the GPL, version 3. The script and the
addresses in it are the source: run it to make the file again.

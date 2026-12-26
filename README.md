# bukuma-filter-list

The filter lists bundled with the app "Bukuma" (ブクマ), in the converted form the app uses.
アプリ「ブクマ」に入れている広告ブロック用の一覧（変換後）です。

Each app version has its own folder. `sources.txt` in the folder records which lists were combined and their dates.

| File | Use |
|---|---|
| `ios.json` | WebKit content rule list (iOS) |
| `android.json` | Rules used on Android |
| `android-hosts.txt` | Host list used on Android |

## Sources

- **EasyList** — © The EasyList authors (https://easylist.to/). Used under Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0), https://creativecommons.org/licenses/by-sa/3.0/
- **もちフィルタ・たまごフィルタ** — https://github.com/eEIi0A5L/adblock_filter. Published as CC0 1.0 Universal, https://creativecommons.org/publicdomain/zero/1.0/
- Rules written for this app.

## Changes

The source lists were converted to JSON for iOS and Android, rules that those formats cannot express were removed, and the lists above were combined with rules written for this app.

## License

The converted lists in this repository are licensed under CC BY-SA 3.0 (https://creativecommons.org/licenses/by-sa/3.0/).

The EasyList authors do not endorse this app.

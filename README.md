# Which blocks work with which Rex

Custom blocks are experimental in Rex, so a new version can break them. This is checked every day, and says whether each block loads and draws without errors in a hidden Rex on Linux. `loads` means that it wasn't drawn, because it only works beside others. This doesn't try a block's features, and some blocks are made for macOS.

| Block | 1.1.0-preview.4 |
| --- | --- |
| [rex-agents](https://github.com/junr03/rex-agents) | works |
| [reverb](https://github.com/nurel07/rex-packs) | works |
| [rex-roster](https://github.com/wekkit/rex-roster) | loads |
| [rex-sidebar](https://github.com/HanryYu/rex-sidebar) | works |
| [agents](https://github.com/ZBGC/rexkit-examples) | works |
| [feed](https://github.com/ZBGC/rexkit-examples) | works |
| [notes](https://github.com/ZBGC/rexkit-examples) | works |
| [rexkit-chat](https://github.com/ZBGC/rexkit-examples) | works |
| [rexkit-review](https://github.com/ZBGC/rexkit-examples) | works |
| [rexkit-usage](https://github.com/ZBGC/rexkit-examples) | works |
| [rexkit-projects](https://github.com/ZBGC/rexkit-projects) | works |
| [rex-wpm](https://github.com/ZBGC/rex-wpm) | works |

To add a block, or correct how one is set up, change [blocks.json](https://github.com/ZBGC/rexkit/blob/main/compat/blocks.json). To check your own block in the same way: `rexkit check`.

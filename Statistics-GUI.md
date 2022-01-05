The statistics GUI is a menu displayed to view all player game statistics tracked by the plugin. Statistics collected
are:

- Games played
- Wins
- Losses
- Draws
- Blocks mined
- Splegg shots
- Bow spleef shots

## Display the statistics GUI

It's possible to view statistics for each extension, as well as view global/total statistics.

### Extension-specific

> `/<mode> stats [player]`
>
> Example: /splegg stats<br>
> Example: /splegg stats Flappy

### Global

> `/<mode> stats [player] global`
>
> Example: /splegg stats global<br>
> Example: /splegg stats Flappy global
>
> **Note**: The behavior for global statistics will remain the same even if the main command changes, hence it is recommended to create a united alias for one of the global statistics command to avoid confusion.

**Permission**:

- `spleefx.<mode>.stats` to view self stats
- `spleefx.<mode>.stats.others` to view other people's statistics

## Customize the statistics GUI

The statistics GUI settings can be customized through `/plugins/SpleefX/gui/statistics-gui.yml`.

| Field | Description | |--|--| | Title | The title of the inventory. Can accept `{player}` as a placeholder for the
player's name, and `{extension}` as a placeholder for the extension's display name | | Rows | The amount of rows this
menu has | | Items | The GUI items. See [this](Configuration-Specs#items) to understand the format |

## Placeholders

| Placeholder | Description | |--|--| | {games_played} | The games played | | {wins} | The player wins | | {losses} |
The player losses | | {draws} | The player draws | | {blocks_mined} | The blocks mined *(in case of splegg, this will
include blocks that were destroyed by projectiles as well.)* | | {splegg_shots} | The amount of egg shot in splegg | |
{bow_spleef_shots} | The amount of arrows shot in bow spleef |

## Reload the statistics GUI

To reload the statistics GUI, run `/spleefx reload`.
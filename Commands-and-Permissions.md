# Commands and Permissions

**Custom Flight** provides a simple command for toggling flight mode, along with permissions to control who can use it.

## Commands

### `/fly`

The `/fly` command allows players to toggle their flight mode or control flight mode for other players.

- **Usage**: `/fly [player] [speed]`
  - `[player]` (optional): Specify another player's username to toggle their flight mode.
  - `[speed]` (optional): Set a custom flight speed (100 - 1000 scale).

#### Examples
- `/fly`: Toggles flight for yourself.
- `/fly Alex`: Toggles flight for player `Alex`.
- `/fly Alex 800`: Toggles flight for `Alex` with a speed of `800`.

## Permissions

### `flyplugin.fly`
- **Description**: Grants permission to use the `/fly` command.
- **Default**: Enabled for all players.
- **Example**: Use a permissions plugin like LuckPerms to grant or restrict this permission as needed.

Head over to the [Configuration](https://github.com/RiskyRobot74/custom-flight/wiki/Configuration) page to learn how to set up and customize `plugin.yml`.
# Configuration

The plugin uses a `plugin.yml` file for configuration. Here's a breakdown of the available options:

## Sample Configuration

```yaml
name: CustomFlight
version: '1.0'
main: me.RiskyRobot74.CustomFlight
api-version: 1.21
commands:
  fly:
    description: Toggles flight mode for the player and sets flight speed.
    usage: /fly [player] [speed]
    permission: flyplugin.fly
permissions:
  flyplugin.fly:
    description: Allows use of the /fly command.
    default: true
```

## Key Configuration Options

- **`name`**: The plugin's name (`CustomFlight`).
- **`main`**: The main class path (`me.RiskyRobot74.CustomFlight`).
- **`api-version`**: Set this to match your Minecraft version (`1.21`).
- **`commands`**: Defines the `/fly` command description, usage, and permission.
- **`permissions`**: Configures `flyplugin.fly`, allowing players access to `/fly`.

After editing `plugin.yml`, save and restart the server to apply changes.
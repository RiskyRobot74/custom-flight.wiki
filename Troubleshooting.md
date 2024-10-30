# Troubleshooting

If you're experiencing issues with the **Custom Flight** plugin, this page provides common solutions.

## Common Issues

### 1. Command Not Recognized
- **Problem**: The `/fly` command isn’t recognized.
- **Solution**: Ensure the `plugin.yml` file is correctly formatted and located at the root of the JAR. Confirm that the `commands` section includes `fly`.

### 2. Permissions Not Working
- **Problem**: Players can't use `/fly`.
- **Solution**: Check if your permissions plugin (e.g., LuckPerms) has the `flyplugin.fly` permission set up. You may need to grant this permission to the appropriate groups or players.

### 3. Plugin Fails to Load
- **Problem**: Server logs show `[CustomFlight] failed to load`.
- **Solution**: Confirm that `plugin.yml` is located at the JAR root. Ensure your server is running a compatible version of Paper and Java (Java 21).

If you encounter issues beyond these, check the server logs for error messages or seek support.
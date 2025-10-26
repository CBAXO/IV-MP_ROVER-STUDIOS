# IV-MP (GTA IV Multiplayer Platform)

A comprehensive multiplayer modding platform for Grand Theft Auto IV, similar to MTA:SA or FiveM. This project enables developers and players to create custom servers, join them, and modify the game through scripts and mods.

## Features

- **Multi-client Server**: Supports up to 32 players simultaneously
- **Lua Scripting Engine**: Full Lua scripting support with MoonSharp
- **Real-time Synchronization**: Player positions, vehicles, and game state
- **Hot-reload Modding**: Dynamic mod loading and reloading during runtime
- **WPF Launcher**: User-friendly client launcher with server browser
- **Event System**: Comprehensive event system for mod development
- **Anti-cheat Framework**: Basic anti-cheat system (expandable)
- **Configuration Management**: JSON-based configuration system
- **Logging System**: Comprehensive logging with Serilog

## Project Structure

```
IV-MP_RO/
├── src/
│   ├── Common/           # Shared models and utilities
│   ├── Server/           # Server core implementation
│   ├── Launcher/         # WPF client launcher
│   ├── ModdingAPI/       # Lua scripting and mod system
│   └── GameBridge/       # Game state simulation (for testing)
├── mods/                 # Server-side Lua mods
├── config/               # Configuration files
├── docs/                 # Documentation
└── examples/             # Example mods and scripts
```

## Quick Start

### Prerequisites

- .NET 8.0 SDK
- Visual Studio 2022 or VS Code
- Windows 10/11

### Building the Project

1. Clone the repository:
```bash
git clone <repository-url>
cd IV-MP_RO
```

2. Restore NuGet packages:
```bash
dotnet restore
```

3. Build the solution:
```bash
dotnet build
```

### Running the Server

1. Navigate to the server directory:
```bash
cd src/Server
```

2. Run the server:
```bash
dotnet run
```

The server will start on port 7777 by default. You can modify the configuration in `config/server.json`.

### Running the Launcher

1. Navigate to the launcher directory:
```bash
cd src/Launcher
```

2. Run the launcher:
```bash
dotnet run
```

The launcher will open a WPF window where you can connect to servers.

## Server Commands

When running the server, you can use these console commands:

- `help` - Show available commands
- `status` - Display server status
- `players` - List connected players
- `kick <player_name> [reason]` - Kick a player
- `say <message>` - Broadcast a message to all players
- `mods` - List loaded mods
- `reload <mod_name>` - Reload a specific mod
- `quit` - Stop the server

## Modding

### Creating Lua Mods

Create `.lua` files in the `mods/` directory. Here's a simple example:

```lua
-- welcome.lua
function onLoad()
    print("Welcome mod loaded!")
end

function onPlayerJoin(player)
    sendMessage(player.Id, "Welcome to the server, " .. player.Name .. "!")
end

-- Register event handlers
addEventHandler("onPlayerJoin", onPlayerJoin)
```

### Available Events

- `onPlayerJoin(player)` - When a player joins the server
- `onPlayerLeave(player)` - When a player leaves the server
- `onPlayerChat(player, message)` - When a player sends a chat message
- `onServerTick()` - Called every server tick (60 times per second)

### API Functions

#### Player Functions
- `getPlayer(id)` - Get player by ID
- `getPlayerByName(name)` - Get player by name
- `getAllPlayers()` - Get all connected players
- `sendMessage(playerId, message)` - Send message to specific player
- `sendMessageToAll(message)` - Send message to all players
- `kickPlayer(playerId, reason)` - Kick a player
- `getPlayerPosition(playerId)` - Get player position
- `setPlayerPosition(playerId, x, y, z)` - Set player position
- `getPlayerHealth(playerId)` - Get player health
- `setPlayerHealth(playerId, health)` - Set player health

#### Server Functions
- `getServerName()` - Get server name
- `getPlayerCount()` - Get current player count
- `getMaxPlayers()` - Get maximum players
- `shutdown(reason)` - Shutdown the server

#### Utility Functions
- `print(message)` - Print to console
- `log(message)` - Log information message
- `logWarning(message)` - Log warning message
- `logError(message)` - Log error message
- `getTime()` - Get current timestamp

## Configuration

### Server Configuration (`config/server.json`)

```json
{
  "ServerName": "My IV-MP Server",
  "ServerDescription": "A custom IV-MP server",
  "Port": 7777,
  "MaxPlayers": 32,
  "EnableMods": true,
  "EnableHotReload": true,
  "TickRate": 60,
  "LogLevel": "Information"
}
```

### Launcher Configuration

The launcher automatically saves settings to `%AppData%/IV-MP/launcher.json`.

## Network Protocol

The platform uses UDP for real-time communication with the following message types:

- `PlayerConnect` - Initial connection request
- `PlayerJoin` - Join confirmation
- `PlayerLeave` - Player disconnect
- `ChatMessage` - Chat communication
- `PlayerPositionUpdate` - Position synchronization
- `ServerMessage` - Server announcements
- `KeepAlive` - Connection maintenance

## Development

### Adding New Features

1. **Server-side**: Add functionality to the `Server` project
2. **Client-side**: Modify the `Launcher` project
3. **Modding API**: Extend the `ModdingAPI` project
4. **Shared**: Add common models to the `Common` project

### Testing

The project includes a `GameBridge` component that simulates game state for testing without requiring GTA IV.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is for educational and development purposes. Ensure you comply with GTA IV's terms of service when using this platform.

## Roadmap

- [ ] Real GTA IV integration (memory injection)
- [ ] Vehicle synchronization
- [ ] Weapon synchronization
- [ ] Database integration (SQLite/MongoDB)
- [ ] Web-based server administration
- [ ] Voice chat integration
- [ ] Custom map support
- [ ] Resource streaming system

## Support

For questions and support, please open an issue on the repository.

# 🚗 LP Vehicle Spawner

A standalone FiveM vehicle spawner script with **ox_lib** integration, featuring ground-level spawning (txCar-style), customizable keybinds, cooldown system, and vehicle deletion.

## ✨ Features

- **🎯 Smart Ground Spawning** - Vehicles spawn properly on the ground using raycast detection
- **⌨️ Customizable Keybind** - Default F5 key (players can rebind in FiveM settings)
- **⏱️ Cooldown System** - Configurable spawn cooldown to prevent spam
- **🗑️ Vehicle Management** - Delete your spawned vehicle through the menu
- **🔒 Server-Side Validation** - Prevents unauthorized vehicle spawning
- **📋 ox_lib Menu** - Clean and modern menu interface
- **🚀 Auto-Warp** - Automatically places player in driver's seat
- **🎨 Custom License Plates** - Spawned vehicles get "SPAWNED" plate

## 📋 Requirements

- [ox_lib](https://github.com/overextended/ox_lib) - Required dependency

## 📦 Installation

1. Download and extract the `lp_vehspawner` folder to your server's `resources` directory
2. Ensure you have `ox_lib` installed and started before this resource
3. Add the following to your `server.cfg`:

```cfg
ensure ox_lib
ensure lp_vehspawner
```

## ⚙️ Configuration

Edit `config.lua` to customize the script:

```lua
Config = {}

-- Add or remove vehicles from the spawn menu
Config.AllowedVehicles = {
    { label = "Velociraptor6x6", model = "velociraptor" },
    { label = "tgrcara4x4", model = "tgrcara" },
    -- Add more vehicles here
}

-- Default keybind (players can change in Settings → Key Bindings → FiveM)
Config.DefaultKey = 'f5'

-- Cooldown between spawns (in seconds)
Config.SpawnCooldown = 5

-- Distance in front of player to spawn vehicle (in GTA units)
Config.SpawnDistance = 4.0
```

### Adding Vehicles

To add a new vehicle to the spawner, add an entry to `Config.AllowedVehicles`:

```lua
{ label = "Display Name", model = "spawncode" },
```

**Example:**
```lua
{ label = "Sultan RS", model = "sultanrs" },
{ label = "Dodge Charger", model = "charger" },
```

## 🎮 Usage

### Opening the Menu

- **Keybind:** Press `F5` (or your custom keybind)
- **Command:** Type `/spawnveh` in chat

### Spawning a Vehicle

1. Open the vehicle spawner menu
2. Select a vehicle from the list
3. The vehicle will spawn in front of you and you'll be placed in the driver's seat

### Deleting Your Vehicle

1. Open the vehicle spawner menu
2. Click on "🗑️ Delete Spawned Vehicle" option
3. Your previously spawned vehicle will be removed

## 🔧 How It Works

### Client-Side (`client.lua`)
- Handles menu display and user interaction
- Manages cooldown timer
- Performs ground-level raycast for proper vehicle placement
- Handles vehicle spawning and deletion

### Server-Side (`server.lua`)
- Validates spawn requests against allowed vehicles list
- Prevents unauthorized vehicle spawning
- Logs unauthorized spawn attempts

### Ground Spawning System
The script uses raycast detection (similar to txCar) to ensure vehicles spawn properly on the ground, preventing them from floating or falling through the map.

## 🛡️ Security Features

- **Server-side validation** - All spawn requests are validated on the server
- **Whitelist system** - Only vehicles in `Config.AllowedVehicles` can be spawned
- **Cooldown protection** - Prevents spawn spam
- **Logging** - Unauthorized spawn attempts are logged to console

## 📝 Commands

| Command | Description |
|---------|-------------|
| `/spawnveh` | Opens the vehicle spawner menu |

## 🎯 Keybinds

Players can customize the keybind by going to:
**ESC → Settings → Key Bindings → FiveM → Open Vehicle Spawner Menu**

## 🐛 Troubleshooting

### Vehicle doesn't spawn
- Ensure the vehicle model exists on your server
- Check that the model name is correct in `config.lua`
- Verify the vehicle addon is properly installed and streamed

### Menu doesn't open
- Ensure `ox_lib` is started before `lp_vehspawner`
- Check F8 console for any errors
- Try using `/spawnveh` command instead of keybind

### Vehicle spawns in the air or underground
- The script uses raycast detection, but some locations may have issues
- Try spawning in a different location
- Adjust `Config.SpawnDistance` if needed

## 📄 License

This resource is open source. Feel free to modify and use it for your server.

## 👤 Credits

**Author:** Spidey  
**Version:** 1.5.0

## 🔄 Changelog

### v1.5.0
- Initial release with ox_lib integration
- Ground-level spawning system
- Cooldown and deletion features
- Server-side validation

---

**Need help?** Check the FiveM forums or create an issue on GitHub.

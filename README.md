 Warlordlands

A strategic turn-based multiplayer game built with Node.js/Express and MariaDB.

CC BY-NC-SA 4.0

https://creativecommons.org/licenses/by-nc-sa/4.0/

## Overview

Warlordlands consists of two separate Node.js servers:

1. **Game Server** (`server.js`) - The main game interface for players
   - Port: 3000 (default)
   - Player authentication and registration
   - Game interface (Home, Armies, Units, Map)
   - Turn-based command system
2. **Admin Server** (`admin/server.js`) - Administrative interface for game management
   - Port: 4000 (default)
   - Database management interfac
   - User management

## Prerequisites

- Node.js (v14 or higher)
- MariaDB/MySQL database
- Warlordlands database setup (run the SQL scripts first)

## Installation

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Set up environment variables**:
   Create a `.env` file in the root directory:
   ```
   # Database Configuration
   DB_HOST=localhost
   DB_USER=warlordlands_user
   DB_PASSWORD=your_password
   DB_NAME=warlordlands
   
   # Game Server Configuration
   GAME_PORT=3000
   GAME_SESSION_SECRET=your-game-session-secret-key-change-this-in-production
   
   # Admin Server Configuration
   ADMIN_PORT=4000
   ADMIN_SESSION_SECRET=your-admin-session-secret-key-change-this-in-production
   
   # Security (set to true in production with HTTPS)
   NODE_ENV=development
   ```

3. **Set up the database**:
   ```bash
   # Run the database creation script
   mysql -u root -p < dbscripts/001_create_database.sql
   
   # Run the sample data script
   mysql -u root -p < dbscripts/100_sample_data.sql
   ```

4. **Create password hashes**:
   
   **For admin users:**
   ```bash
   # Generate a password hash (replace 'your_password' with actual password)
   node -e "const bcrypt = require('bcrypt'); bcrypt.hash('your_password', 10).then(hash => console.log(hash));"
   ```
   
   Update the sample data script with the generated hash:
   ```sql
   UPDATE users SET password_hash = 'generated_hash_here' WHERE nick = 'admin';
   ```
   
   **For game players:**
   Players can register through the game interface at `http://localhost:3000/register`

## Usage

### Running Both Servers

You can run both servers simultaneously for full functionality:

**Terminal 1 - Game Server:**
```bash
# Development mode with auto-restart
npm run dev

# Production mode
npm start
```

**Terminal 2 - Admin Server:**
```bash
# Development mode with auto-restart
npm run dev_admin

# Production mode
npm run start_admin
```

### Accessing the Applications

1. **Game Interface** (for players):
   - URL: `http://localhost:3000`
   - Features:
     - Player registration and login
     - View armies and units
     - Interactive world map
     - Issue commands to armies
     - Turn-based gameplay

2. **Admin Panel** (for administrators):
   - URL: `http://localhost:4000`
   - Login credentials:
     - Username: `admin`
     - Password: `your_password` (or whatever you set)
   - Features:
     - Manage all database tables
     - Create/edit/delete game entities
     - Manage players and realms
     - Configure game turns
     - View and manage commands

## Security Notes

- Change the default admin password in production
- Use HTTPS in production environments
- Update both session secrets (game and admin)
- Use different session secrets for each server
- Consider implementing rate limiting
- Add input validation for production use
- Keep the two servers on separate ports

## Development

- **Auto-restart**: Use `npm run dev` (game) and `npm run dev_admin` (admin) for development
- **Logs**: Check console output for errors in both terminals
- **Database**: Ensure MariaDB is running and accessible
- **Turn Scheduler**: The game server includes an automated turn scheduler that processes game turns
- **Ports**: Game server (3000) and Admin server (4000) must not conflict

## File Structure

```
warlordlands/
├── server.js                      # Game server (port 3000)
├── package.json                   # Dependencies and scripts
├── .env                           # Environment configuration
│
├── views/                         # Game interface templates
│   ├── layout.ejs                # Game layout
│   ├── login.ejs                 # Player login
│   ├── register.ejs              # Player registration
│   ├── home.ejs                  # Player dashboard
│   ├── armies.ejs                # Armies page
│   └── map.ejs                   # Interactive map
│
├── admin/                         # Admin server (port 4000)
│   ├── server.js                 # Admin server file
│   └── views/                    # Admin interface templates
│       ├── layout.ejs            # Admin layout
│       ├── login.ejs             # Admin login
│       ├── admin.ejs             # Admin dashboard
│       ├── table.ejs             # Table listing
│       ├── edit.ejs              # Edit form
│       └── add.ejs               # Add form
│
├── game/                          # Game logic modules
│   ├── systems/                  # Game systems
│   │   ├── TurnScheduler.js     # Automated turn processing
│   │   ├── GameTurnManager.js   # Turn management
│   │   └── CombatEngine.js      # Combat resolution
│   └── world/                    # World management
│       └── Map.js                # Map data and logic
│
├── public/                        # Static assets
│   └── css/                      # Stylesheets
│       └── map.css               # Map-specific styles
│
└── dbscripts/                     # Database scripts
    ├── 001_create_database.sql   # Database schema
    └── 100_sample_data.sql       # Sample data
```

## Game Features

### Turn-Based System
- Automated turn processing with configurable intervals
- Players issue commands during active turns
- Commands are executed when turns are processed
- Turn history and status tracking

### Strategic Map
- Interactive hex-based map
- Multiple terrain types (forest, mountains, water, desert, hills)
- Army positioning and movement
- Fog of war system

### Army Management
- Create and manage multiple armies
- Assign units to armies
- Issue movement commands
- Track army positions and status

### Unit System
- Multiple unit classes with unique attributes
- Unit hitpoints and combat stats
- Unit keywords for special abilities
- Hierarchical organization (Realm → Army → Unit)

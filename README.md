# 🎮 Random Minecraft Server Finder

A simple, beautiful web application that helps you discover random Minecraft servers from the Server Seeker database.

![Minecraft Server Finder](https://img.shields.io/badge/Minecraft-Server%20Finder-green?style=for-the-badge&logo=minecraft)

## ✨ Features

- 🎲 **Random Server Discovery** - Find random Minecraft servers with one click
- 🔍 **Smart Filtering** - Filter by description keywords (survival, creative, skyblock, etc.)
- 📦 **Version Search** - Find servers running specific Minecraft versions
- 📊 **Detailed Server Info** - View players online, version, last seen, and country
- 🖼️ **Server Icons** - Display server favicons when available
- 📱 **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- ⚡ **Fast & Lightweight** - Pure HTML/CSS/JavaScript, no dependencies

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)

1. **Fork this repository** or create a new one
2. **Upload `index.html`** to your repository
3. Go to **Settings** → **Pages**
4. Select **main branch** as source
5. Your site will be live at `https://yourusername.github.io/repo-name/`

### Option 2: Local Development

1. **Download `index.html`**
2. **Open it** in any modern web browser
3. Start discovering servers!

No build process, no dependencies, no installation required!

## 🎯 Usage

### Basic Search
1. Click **"Find Random Server"** to discover a random Minecraft server
2. Server information will be displayed including:
   - Server IP and port
   - Players online
   - Minecraft version
   - Last seen time
   - Country location

### Advanced Filtering

**Filter by Description:**
```
survival
creative
skyblock
prison
faction
```

**Filter by Version:**
```
1.20.1
1.19.4
1.8.9
```

**Combine Filters:**
- Description: `survival`
- Version: `1.20.1`
- Click **"Find Random Server"**

## 🔧 How It Works

This website uses the [Server Seeker API](https://api.serverseeker.net) to fetch random Minecraft servers from their extensive database.

**API Endpoint:**
```
GET https://api.serverseeker.net/random
```

**Optional Parameters:**
- `description` - Filter by server description keywords
- `version` - Filter by Minecraft version

**Example:**
```
https://api.serverseeker.net/random?description=survival&version=1.20.1
```

## 📝 API Response Format

The API returns server data in the following format:

```json
{
  "ok": true,
  "data": {
    "ip": 2886729984,
    "port": 25565,
    "description": "A Minecraft Server",
    "players": {
      "online": 5,
      "max": 20
    },
    "version": {
      "name": "1.20.1"
    },
    "icon": "data:image/png;base64,...",
    "lastSeen": 1234567890,
    "country": "US"
  }
}
```

## 🛠️ Customization

### Changing Colors

Edit the CSS gradient in the `<style>` section:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

Replace with your preferred colors:
```css
background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
```

### Adding More Filters

You can extend the search form to include additional filters like:
- Player count ranges
- Country filtering
- Protocol version
- MOTD keywords

## 📊 Server Seeker Database

Server Seeker maintains a database of millions of Minecraft servers discovered through network scanning. The database includes:

- **Java Edition** servers (default port 25565)
- **Bedrock Edition** servers (default port 19132)
- Server metadata (version, players, MOTD)
- Historical data (last seen, player lists)
- Geographic information (country, ISP)

## 🤝 Contributing

Contributions are welcome! Here are some ideas:

- Add more search filters
- Implement server history tracking
- Add favorites/bookmarks feature
- Create dark mode toggle
- Add server statistics charts
- Implement server comparison feature

## ⚠️ Disclaimer

This tool is for educational and discovery purposes only. Please:

- Respect server rules and communities
- Don't use this for malicious purposes
- Be aware that not all servers may be actively maintained
- Some servers may be private or whitelist-only

## 📜 License

This project is open source and available under the MIT License.

## 🔗 Related Projects

- [Server Seeker Discord Bot](https://github.com/Minecraft-Server-Scanner-Discord-Bot) - Discord bot for server scanning
- [Server Seeker API](https://api.serverseeker.net) - Official API documentation
- [Minecraft Server Scanner](https://github.com/ServerSeeker) - Server scanning tools

## 💬 Support

Having issues? Here are some common solutions:


**Website not loading servers?**
- Check your internet connection
- Verify the API is online at [api.serverseeker.net](https://api.serverseeker.net)
- Clear your browser cache

**Server IP not connecting?**
- Some servers may be offline or private
- Verify the IP and port are correct
- Check if the server is whitelisted

## 🙏 Credits

- **Server Seeker** for providing the API
- **Minecraft** by Mojang Studios
- Built with ❤️ using vanilla HTML, CSS, and JavaScript

---

**Happy Server Hunting! 🎮✨**

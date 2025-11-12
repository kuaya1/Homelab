# 🏰 Digital Fortress - Network Topology Dashboard

An interactive, sovereign network topology visualization for my homelab infrastructure.

## 🎯 Features

- **100% Local & Offline Capable** - No cloud dependencies
- **Interactive Topology Map** - Visual representation of entire network
- **3-Layer Architecture** - Foundation → Infrastructure → Experience
- **Dynamic Data-Driven** - All devices managed via JSON configuration
- **VLAN Filtering** - Highlight and filter by network segments
- **Mastery Mode** - Add, edit, and manage devices directly in the UI
- **Detail Panels** - View comprehensive device information including firewall rules
- **Export/Import** - Backup and restore network blueprints

## 🚀 Quick Start

Simply open `topology.html` in any modern web browser:

```bash
# Using Python
python -m http.server 8000

# Or just open directly
open topology.html
```

Then navigate to `http://localhost:8000/topology.html`

## 🏗️ Architecture

### Layer 1: The Foundation
- ISP connections with automatic failover
- Internet gateway and WAN connectivity

### Layer 2: The Infrastructure
- UniFi Dream Machine SE (Gateway/Firewall)
- UniFi switches and WiFi 7 access points
- Proxmox hypervisor nodes
- Network attached storage (NAS)

### Layer 3: The Experience
- Virtual machines (Home Assistant, services)
- LXC containers (Ollama AI, applications)
- IoT devices and smart home infrastructure
- Client endpoints (phones, tablets, computers)

## 🛡️ VLANs

- **MANAGEMENT (10)** - Network equipment and Proxmox
- **IOT (20)** - Smart home devices (internet blocked)
- **TRUSTED (30)** - Family devices and workstations
- **STORAGE (60)** - NAS and backup systems (isolated)

## 🎨 Design Philosophy

- **Sovereign First** - Local control, no cloud dependencies
- **Offline Capable** - Critical systems work without internet
- **Zero Trust** - Segmented networks with firewall rules
- **Privacy Focused** - All AI and automation runs locally

## 📝 Usage

### View Mode
- Click any device to see detailed information
- Use VLAN filters in sidebar to highlight network segments
- Collapse/expand layers with accordion headers

### Mastery Mode
1. Click **Mastery Mode** button
2. Add new devices with **+ Add Device**
3. Edit existing devices by clicking them and selecting **Edit Device**
4. Export blueprints for backup
5. Import previously saved configurations

## 🔧 Customization

All network data is stored in the `fortressData` JSON object at the top of the `<script>` section. Edit this to customize:

- Devices and their properties
- Connection topology
- VLAN configurations
- Firewall rules
- Device specifications

## 📊 Stack

- Pure HTML5/CSS3/JavaScript
- No external dependencies
- Single file architecture
- SVG for connection lines
- UniFi-inspired light theme

## 🙏 Acknowledgments

Built with the philosophy of digital sovereignty and local-first computing.

---

**Status:** ✅ Production Ready  
**Last Updated:** November 2025

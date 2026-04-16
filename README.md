# Remote Control System via Java Socket & OpenVPN

A lightweight remote control system that enables communication and command execution between two devices using Java Socket programming over a secure OpenVPN tunnel.

## Features

- 💬 **Cross-Device Messaging** - Send text messages between connected devices
- 🧮 **Remote Application Launch** - Open Calculator on the target device
- 📝 **Remote Notepad** - Launch Notepad on the target device  
- ⏻ **System Power Control** - Execute remote Shutdown and Sleep commands

## Prerequisites

- Java Development Kit (JDK) 8 or higher
- OpenVPN configuration files (`.ovpn`) for both devices
- Both devices must connect to the **same OpenVPN server**

## Setup Instructions

### 1. Configure OpenVPN

1. Place the identical `.ovpn` configuration file on both devices
2. Connect both devices to the same OpenVPN server
3. Verify both devices are on the same virtual network (check assigned VPN IPs)

### 2. Run the Server (Receiver)

The **Server** acts as the receiver that listens for incoming commands.

```bash
# Compile
javac Server.java

# Run
java Server
```

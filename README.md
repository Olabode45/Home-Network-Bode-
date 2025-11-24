# lab assignment
# 🏠 Home Network Documentation – Bode

---

## 📌 Physical Topology

- **Modem**: Bell MTS Fiber Modem – Living Room
- **Router**: TP-Link Archer AX55 – Living Room shelf
- **Switch**: Netgear GS308 – Office desk
- **Access Point**: TP-Link EAP225 – Upstairs hallway
- **Devices**:
  - Acer Laptop (Wi-Fi) – Bedroom
  - Xbox Series X (Ethernet) – Living Room
  - Smart TV (Wi-Fi) – Living Room
  - Raspberry Pi (Ethernet) – Office

---

## 🧠 Logical Topology

- **IP Range**: 192.168.100.0/24  
- **Router IP**: 192.168.100.1  
- **DHCP Range**: 192.168.100.100–192.168.100.199  
- **Static IPs**:
  - Raspberry Pi: 192.168.100.143  
  - Xbox: 192.168.100.120  
- **SSID**: `BodeNet`  
- **VLANs**:
  - VLAN 10: Trusted devices  
  - VLAN 20: Guest Wi-Fi

---

## 🔐 Security Details

- **Wi-Fi Security**: WPA3 enabled
- **MAC Filtering**: Enabled for critical devices
- **Firewall Rules**:
  - Block inbound traffic except port 443
  - Allow outbound DNS, HTTPS
- **Credential Storage**:  
  Passwords stored in **Bitwarden** with 2FA enabled

---

## 🖥️ Devices & Services

| Device         | OS             | Role             |
|----------------|----------------|------------------|
| Acer Laptop    | Windows 10     | Personal use     |
| Raspberry Pi   | Ubuntu Server 22.04 | Local web server |
| Xbox Series X  | Console OS     | Gaming           |
| Smart TV       | Proprietary    | Streaming        |

---

## ⚙️ Device Configurations

- **Router**:  
  - Firmware: Latest  
  - SSID: Hidden  
  - Guest Network: Enabled  
- **Raspberry Pi**:  
  - Apache + PHP installed  
  - SSH enabled with key-based login  
- **Switch**:  
  - Unmanaged, plug-and-play






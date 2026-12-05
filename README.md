> **Mirror backup of [HDO-PRO/Android-System-Toolkit](https://github.com/HDO-PRO/Android-System-Toolkit)** — mirrored copy for archival; development happens on the original repo.

---

> **HDO PRO has officially shut down.** Development has ended and this repository is no longer maintained or monitored. Content remains published for archival purposes only. Thank you to everyone who supported the project.

---

# 📱 Android Tools & System Utilities

<p align="center">
  <img src="https://img.shields.io/badge/Android-Tools-green" />
  <img src="https://img.shields.io/badge/System-Utilities-blue" />
  <img src="https://img.shields.io/badge/Privacy-First-purple" />
  <img src="https://img.shields.io/badge/Root-Optional-orange" />
  <img src="https://img.shields.io/badge/Total-Tools-100+-red" />
</p>

A curated collection of useful Android tools, system utilities, DNS tools, VPN apps, privacy-focused applications, and development resources for power users.

> ⚠️ **Note**: This list is for educational and personal use. Apps and tools are frequently updated, so features and availability may change over time. Always download from official sources and verify permissions.

---

## 🧭 Table of Contents

- [🧰 System Tools](#-system-tools)
- [🌐 DNS & Privacy Tools](#-dns--privacy-tools)
- [🔐 VPN Tools & Privacy](#-vpn-tools--privacy)
- [🔒 Firewall & Network Security](#-firewall--network-security)
- [⚙️ Automation & Productivity](#️-automation--productivity)
- [📁 File Management](#-file-management)
- [🔧 Device Control & Customization](#-device-control--customization)
- [🎮 Gaming & Performance](#-gaming--performance)
- [📊 System Monitoring](#-system-monitoring)
- [🔐 Security & Privacy](#-security--privacy)
- [📱 Communication & Messaging](#-communication--messaging)
- [🌐 Browsing & Web Tools](#-browsing--web-tools)
- [📸 Media & Photography](#-media--photography)
- [🎵 Audio & Music](#-audio--music)
- [📚 Reading & E-books](#-reading--e-books)
- [🛠️ Development Tools](#️-development-tools)
- [🧪 Testing & Debugging](#-testing--debugging)
- [📋 Notes & Documentation](#-notes--documentation)
- [🔧 Utility & Miscellaneous](#-utility--miscellaneous)

---

## 🧰 System Tools

Tools for device optimization, automation, and system control.

### Terminal & Command Line

- **[Termux](https://termux.dev)**  
  *Platforms: Android*  
  Powerful terminal emulator and Linux environment for Android. Run Linux packages, use apt package manager, script with bash/python, and access Linux tools directly on your device. Great for developers and power users.

- **[UserLAnd](https://userland.tech)**  
  *Platforms: Android*  
  Run full Linux distributions on Android without root. Supports Ubuntu, Debian, Arch, and more. Includes VNC server for graphical interface. Easy setup with automatic configuration.

- **[Linux Deploy](https://github.com/meefik/linuxdeploy)**  
  *Platforms: Android*  
  Install and run Linux distributions on Android. Supports multiple distros, GUI via VNC/XServer, and custom configurations. Root access recommended but not always required.

- **[GNURoot Debian](https://github.com/cybern54/gnuroot-debian)**  
  *Platforms: Android*  
  Run Debian GNU/Linux on Android without root. Provides full Debian environment with apt package manager. Lightweight and easy to set up.

### System Optimization

- **[SD Maid](https://sdmaid.app)**  
  *Platforms: Android*  
  Comprehensive storage cleaner that removes leftover files, cache, app data, and system junk. Includes app cleaner, corpse finder, duplicate finder, and system cleaner. Helps free up storage space and improve performance.

- **[CCleaner](https://www.ccleaner.com/ccleaner/android)**  
  *Platforms: Android*  
  Popular system cleaner and optimizer. Clear cache, remove unused files, monitor system resources, and manage installed apps. Simple interface with effective cleaning.

- **[Greenify](https://greenify.github.io/Greenify-APK/)**  
  *Platforms: Android*  
  Battery saver that hibernates background apps. Reduces battery drain by putting apps to sleep when not in use. Works best with root but has non-root mode. Improves battery life significantly.

- **[Hibernator](https://play.google.com/store/apps/details?id=com.urbandroid.hibernator)**  
  *Platforms: Android*  
  Device hibernation and battery optimization tool. Hibernates apps to save battery and improve performance. Auto-hibernation based on usage patterns. Works without root.

### Root Management

- **[Shizuku](https://shizuku.rikka.app)**  
  *Platforms: Android*  
  Allows apps to use system APIs directly with adb/root privileges without requiring root access. Many apps use Shizuku to provide enhanced functionality like permission management, app ops control, and system settings modification.

- **[LSPosed](https://lsposed.org)**  
  *Platforms: Android (root required)*  
  Xposed framework implementation for Android R and above. Allows running modules that modify system behavior without modifying system partitions. Supports a wide range of modules for customization and enhancement.

- **[Magisk](https://github.com/topjohnwu/Magisk)**  
  *Platforms: Android*  
  Systemless root solution that modifies the boot partition instead of system partition. Includes Magisk Hide for root detection bypass, MagiskSU for root management, and supports modules for system modifications.

- **[KernelSU](https://kernelsu.org)**  
  *Platforms: Android*  
  Root solution for Android kernel that works at kernel level. Provides root access without modifying system partitions and supports overlayfs for system modifications.

- **[SuperSU](https://supersu.com)**  
  *Platforms: Android*  
  Classic root management tool. Manage root permissions for apps, configure access settings, and monitor root usage. Widely compatible but older than modern alternatives.

- **[Rootless Pixel Launcher](https://github.com/amirzaidi/Launcher3)**  
  *Platforms: Android*  
  Modified Pixel Launcher that works without root. Provides Pixel launcher features on non-Pixel devices. Includes customization options and smooth performance.

---

## 🌐 DNS & Privacy Tools

Improve speed, privacy, and security with custom DNS solutions.

### DNS Services

- **[1.1.1.1 (Cloudflare WARP)](https://one.one.one.one)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Fast, privacy-focused DNS service from Cloudflare. WARP provides VPN-like protection by encrypting DNS traffic and routing through Cloudflare's network. Includes 1.1.1.1 DNS resolver for faster, more private browsing.

- **[NextDNS](https://nextdns.io)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Router*  
  Fully customizable DNS service with advanced features. Ad-blocking, parental controls, security filtering, analytics, and privacy protection. Works on all devices and can be configured via app or router settings.

- **[AdGuard](https://adguard.com)**  
  *Platforms: Android, iOS, Windows, macOS, Browser extensions*  
  Comprehensive ad-blocking and privacy solution. Blocks ads, trackers, and malicious domains at DNS level across all apps and browsers. Includes AdGuard DNS, AdGuard VPN, and browser extensions for complete protection.

- **[RethinkDNS](https://rethinkdns.com)**  
  *Platforms: Android, Windows, macOS, Linux, Router*  
  Open-source DNS resolver with built-in firewall capabilities. Blocks trackers, ads, and malware. Includes firewall features to control app network access. Highly customizable with multiple DNS profiles.

- **[ControlD](https://controld.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Router*  
  Privacy-focused DNS service with customizable filtering. Ad-blocking, malware protection, parental controls, and content filtering. Supports multiple profiles and detailed analytics.

- **[Quad9](https://quad9.net)**  
  *Platforms: All platforms*  
  Security-focused DNS service that blocks malicious domains. Provides fast, secure DNS resolution with privacy protection. No logging of user data.

- **[OpenDNS](https://www.opendns.com)**  
  *Platforms: All platforms*  
  Reliable DNS service with security features. Family shield for parental controls, phishing protection, and content filtering. Cisco-owned with global infrastructure.

- **[Cloudflare DNS](https://developers.cloudflare.com/1.1.1.1/)**  
  *Platforms: All platforms*  
  1.1.1.1 and 1.0.0.1 DNS servers. Fast, privacy-focused DNS resolver. No logging, fast response times, and security features.

### DNS Changer Apps

- **[DNS Changer](https://play.google.com/store/apps/details?id=com.farmerbb.dnschanger)**  
  *Platforms: Android*  
  Change DNS settings without root. Works on mobile data and Wi-Fi. Supports custom DNS servers and profiles. Simple and effective.

- **[DNS Override](https://play.google.com/store/apps/details?id=com.joostverdoom.dnsoverride)**  
  *Platforms: Android*  
  Override DNS settings for specific networks. Set custom DNS for Wi-Fi and mobile data. No root required.

- **[IPv4/IPv6 DNS Changer](https://play.google.com/store/apps/details?id=com.dnschanger.dnschanger)**  
  *Platforms: Android*  
  Change DNS settings for IPv4 and IPv6. Supports multiple DNS profiles and automatic switching. Works without root.

---

## 🔐 VPN Tools & Privacy

Secure your connection and protect your online identity.

### VPN Services

- **[Proton VPN](https://protonvpn.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Privacy-first VPN with strong encryption and strict no-logs policy. Based in Switzerland with strong privacy laws. Free tier available with unlimited data. Includes Secure Core servers, DNS leak protection, and kill switch.

- **[WireGuard](https://www.wireguard.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Router*  
  Lightweight, fast, and modern VPN protocol known for performance and simplicity. Uses state-of-the-art cryptography. Many VPN services use WireGuard as their protocol. Open-source and audited.

- **[OpenVPN](https://openvpn.net)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Router*  
  Widely used open-source VPN solution for secure encrypted connections. Highly configurable and supports various encryption methods. Used by many commercial VPN services. OpenVPN Connect app available for easy setup.

- **[Mullvad VPN](https://mullvad.net)**  
  *Platforms: Android, Windows, macOS, Linux*  
  Privacy-focused VPN with anonymous account system. No email required, payment via crypto/cash. Strict no-logs policy based in Sweden. WireGuard protocol. Flat pricing model, no data caps.

- **[IVPN](https://ivpn.net)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  No-logs VPN with multi-hop connections and anti-tracking features. Based in Gibraltar with strong privacy laws. WireGuard, OpenVPN, and IKEv2 protocols. Includes anti-fingerprinting and ad-blocking features.

- **[NordVPN](https://nordvpn.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Popular VPN with extensive server network. Double VPN, onion over VPN, dedicated IP, and threat protection. Strong encryption and no-logs policy.

- **[Surfshark](https://surfshark.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Budget-friendly VPN with unlimited devices. CleanWeb ad-blocking, multi-hop, and camouflage mode. Good performance and strong privacy features.

- **[ExpressVPN](https://www.expressvpn.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Router*  
  Premium VPN service with fast speeds and strong encryption. Large server network, split tunneling, and MediaStreamer for streaming. Higher price but excellent performance.

- **[TunnelBear](https://www.tunnelbear.com)**  
  *Platforms: Android, iOS, Windows, macOS*  
  User-friendly VPN with simple interface. GhostBear for bypassing censorship, VigilantBear for kill switch. Free tier with limited data.

### VPN Clients

- **[WireGuard Android](https://play.google.com/store/apps/details?id=com.wireguard.android)**  
  *Platforms: Android*  
  Official WireGuard client for Android. Fast, lightweight, and easy to configure. Supports multiple tunnels and QR code setup.

- **[OpenVPN for Android](https://play.google.com/store/apps/details?id=de.blinkt.openvpn)**  
  *Platforms: Android*  
  Feature-rich OpenVPN client. Supports multiple profiles, import from config files, and advanced settings. Open-source and actively maintained.

- **[StrongSwan](https://play.google.com/store/apps/details?id=org.strongswan.android)**  
  *Platforms: Android*  
  IPsec-based VPN client. Supports IKEv1/IKEv2, EAP authentication, and certificate management. Good for enterprise VPN connections.

---

## 🔒 Firewall & Network Security

Control app network access and enhance security.

### Firewall Apps

- **[NetGuard](https://netguard.me)**  
  *Platforms: Android*  
  No-root firewall for blocking internet access per app. Works without root by using local VPN. Block Wi-Fi or mobile data for specific apps. Supports filtering by IP address, domain, and port. Open-source and privacy-focused.

- **[AFWall+](https://github.com/ukanth/afwall)**  
  *Platforms: Android (root required)*  
  Advanced firewall for rooted Android devices. Control inbound and outbound traffic per app. Supports profiles, logging, and custom rules. Based on iptables for powerful network control.

- **[RethinkDNS + Firewall](https://rethinkdns.com)**  
  *Platforms: Android, Windows, macOS, Linux*  
  Combined DNS resolver and firewall. Block trackers, ads, and malware at DNS level. Firewall features control app network access. Supports multiple profiles and detailed logging. Open-source.

- **[Blokada](https://blokada.org)**  
  *Platforms: Android, iOS*  
  Ad blocker with firewall capabilities. Blocks ads across all apps without root. Includes DNS-based blocking and can block specific domains. Free and open-source version available.

- **[NetGuard Pro](https://netguard.me/pro)**  
  *Platforms: Android*  
  Pro version of NetGuard with additional features. Advanced logging, notification filtering, and custom rules. Requires one-time purchase.

- **[Firewall - NoRoot](https://play.google.com/store/apps/details?id=com.stoutner.privacyfirewall)**  
  *Platforms: Android*  
  No-root firewall with comprehensive features. Block apps, allow/deny individual domains, and create custom rules. Based on local VPN like NetGuard.

### Network Analysis

- **[Wireshark](https://www.wireshark.org)**  
  *Platforms: Android (via Termux), Windows, macOS, Linux*  
  Network protocol analyzer. Capture and analyze network traffic in real-time. Deep packet inspection and protocol analysis. Professional tool for network troubleshooting.

- **[Fing](https://www.fing.com)**  
  *Platforms: Android, iOS*  
  Network scanner and analyzer. Discover devices on network, run network speed tests, and troubleshoot connectivity issues. Easy to use for home networks.

- **[Network Analyzer](https://play.google.com/store/apps/details?id=com.faendev.networkanalyzer)**  
  *Platforms: Android*  
  Comprehensive network analysis tool. WiFi analyzer, port scanner, DNS lookup, and ping/traceroute. Great for network diagnostics.

- **[WiFi Analyzer](https://play.google.com/store/apps/details?id=com.farproc.wifi.analyzer)**  
  *Platforms: Android*  
  Analyze WiFi networks and optimize signal. View channel usage, signal strength, and network interference. Helps find best WiFi channel.

---

## ⚙️ Automation & Productivity

Extra tools that improve usability and device control.

### Automation Tools

- **[Tasker](https://tasker.joaoapps.com)**  
  *Platforms: Android*  
  Powerful automation tool for creating custom triggers and actions. Automate tasks based on time, location, app state, events, and more. Supports plugins for extended functionality. Can create complex workflows without programming knowledge.

- **[KDE Connect](https://kdeconnect.kde.org)**  
  *Platforms: Android, Windows, macOS, Linux*  
  Sync phone and PC for file sharing, notifications, clipboard sync, and remote control. Transfer files wirelessly, reply to SMS from computer, use phone as remote input device, and find your phone. Open-source and works across platforms.

- **[Automate](https://llamalab.com/automate)**  
  *Platforms: Android*  
  Automation app with flowchart-based programming. Create automated workflows using visual blocks. Supports triggers, actions, loops, conditions, and variables. Great for users who prefer visual programming over text-based scripting.

- **[MacroDroid](https://macrodroid.com)**  
  *Platforms: Android*  
  Simple automation tool for Android. Create macros with triggers and actions using an easy-to-use interface. Supports location-based, time-based, and event-based automation. Good for beginners to automation.

- **[AutoInput](https://joaoapps.com/autoinput/)**  
  *Platforms: Android*  
  Automate screen interactions and app actions. Simulate taps, swipes, and text input. Works with Tasker for advanced automation scenarios.

- **[IFTTT](https://ifttt.com)**  
  *Platforms: Android, iOS, Web*  
  Web-based automation platform. Create applets that connect different services and devices. Simple if-this-then-that logic with extensive service support.

### Productivity Tools

- **[Pushbullet](https://www.pushbullet.com)**  
  *Platforms: Android, Windows, macOS, Browser*  
  Sync notifications, files, and links between devices. Reply to messages from computer, share clipboard, and send files. Real-time sync across all platforms.

- **[Join](https://joaoapps.com/join/)**  
  *Platforms: Android, Windows, macOS, Linux, Web*  
  Alternative to Pushbullet with more features. Share files, clipboard, notifications, and commands between devices. SMS from computer, remote control, and automation.

- **[Microsoft Your Phone](https://www.microsoft.com/windows/mobile)**  
  *Platforms: Android, Windows*  
  Connect Android phone to Windows PC. View notifications, reply to messages, transfer files, and mirror phone screen. Deep integration with Windows 10/11.

- **[Scrcpy](https://github.com/Genymobile/scrcpy)**  
  *Platforms: Android, Windows, macOS, Linux*  
  Display and control Android device from computer. High performance, low latency screen mirroring. Works via USB or network connection. Open-source and free.

---

## 📁 File Management

Tools for managing files and storage.

### File Managers

- **[Solid Explorer](https://solidexplorer.me)**  
  *Platforms: Android*  
  Feature-rich file manager with cloud storage support. Supports multiple cloud services (Google Drive, Dropbox, OneDrive, etc.), FTP/SFTP, SMB, and WebDAV. Includes dual-pane view, archive support, and root access. Material Design interface.

- **[FX File Explorer](https://nextapp.com/fx)**  
  *Platforms: Android*  
  File manager with root access and network browsing. Supports SMB, FTP, SFTP, WebDAV, and cloud services. Includes hex viewer, text editor, and archive extraction. Root features include system file access and app data management.

- **[Mixplorer](https://mixplorer.com)**  
  *Platforms: Android*  
  File manager with archive support and cloud integration. Handles multiple archive formats (ZIP, RAR, 7z, etc.). Supports cloud services, FTP, SFTP, and SMB. Includes tabbed browsing, root access, and custom themes. Open-source.

- **[Material Files](https://zhanghai.me/materialfiles)**  
  *Platforms: Android*  
  Simple, modern file manager following Material Design guidelines. Clean interface with essential features. Supports root access, cloud storage, and network locations. Open-source and lightweight.

- **[Total Commander](https://www.ghisler.com/android.htm)**  
  *Platforms: Android*  
  Classic file manager with dual-pane interface. FTP, LAN, WebDAV support, plugin system, and extensive customization. Popular power user tool.

- **[Simple Mobile Tools](https://simplemobiletools.github.io)**  
  *Platforms: Android*  
  Suite of simple, open-source Android apps. File Manager, Calendar, Contacts, Notes, and more. No ads, no permissions, and fully customizable.

### Cloud Storage

- **[Google Drive](https://www.google.com/drive)**  
  *Platforms: Android, iOS, Web*  
  Google's cloud storage service. 15GB free storage, integrates with Google ecosystem. Office suite, collaboration features, and AI integration.

- **[Dropbox](https://www.dropbox.com)**  
  *Platforms: Android, iOS, Web*  
  Popular cloud storage with file sync. 2GB free storage, block-level sync, and file sharing. Reliable cross-platform support.

- **[OneDrive](https://onedrive.live.com)**  
  *Platforms: Android, iOS, Web*  
  Microsoft's cloud storage. 5GB free storage, Office integration, and Windows sync. Good for Windows users.

- **[Mega](https://mega.nz)**  
  *Platforms: Android, iOS, Web*  
  Privacy-focused cloud storage with encryption. 20GB free storage, end-to-end encryption, and large file support.

- **[pCloud](https://pcloud.com)**  
  *Platforms: Android, iOS, Web*  
  Cloud storage with lifetime plans. 10GB free storage, file versioning, and media playback. Available in European data centers.

### File Transfer

- **[Send Anywhere](https://send-anywhere.com)**  
  *Platforms: Android, iOS, Web*  
  Simple file transfer without internet. Transfer files via P2P, QR code, or 6-digit key. No account required for basic use.

- **[Xender](https://www.xender.com)**  
  *Platforms: Android, iOS, Web*  
  Fast file transfer without data. Transfer files between devices via WiFi hotspot. Supports cross-platform transfer.

- **[Zapya](https://www.zapya.com)**  
  *Platforms: Android, iOS, Windows, macOS*  
  High-speed file transfer across platforms. Group sharing, QR code transfer, and offline mode. Popular in many regions.

- **[Feem](https://www.feem.com)**  
  *Platforms: Android, iOS, Windows, macOS*  
  Local network file transfer. No internet required, works over WiFi. End-to-end encryption and no account needed.

---

## 🔧 Device Control & Customization

Tools for advanced device control and theming.

### Launchers

- **[QuickSwitch](https://github.com/jkuester/unlauncher)**  
  *Platforms: Android TV*  
  Custom launcher for Android TV devices. Replace default launcher with a more customizable interface. Supports icon packs, custom layouts, and enhanced navigation. Great for Fire TV and Android TV boxes.

- **[Lawnchair](https://lawnchair.info)**  
  *Platforms: Android*  
  Open-source launcher based on Pixel Launcher. Clean, minimal design with customization options. Supports icon packs, custom gestures, and notification dots. Lightweight and actively maintained.

- **[Nova Launcher](https://novalauncher.com)**  
  *Platforms: Android*  
  Highly customizable launcher with extensive features. Custom icon packs, grid size, gestures, dock customization, and unread badges. Prime version adds more features. One of the most popular launchers.

- **[Niagara Launcher](https://niagaralauncher.app)**  
  *Platforms: Android*  
  Minimalist launcher with focus on accessibility. List-based interface, adaptive icons, and gesture controls. Great for one-handed use.

- **[Kvaesitso](https://github.com/MM2-0/Kvaesitso)**  
  *Platforms: Android*  
  Modern, material design launcher. Highly customizable, plugin system, and smooth animations. Open-source and feature-rich.

- **[AIO Launcher](https://play.google.com/store/apps/details?id=com.aio.launcher)**  
  *Platforms: Android*  
  Information-focused launcher. Shows widgets, apps, and information on one screen. Highly customizable and efficient for quick access.

### Backup & Restore

- **[Swift Backup](https://swiftbackup.app)**  
  *Platforms: Android*  
  Backup apps, data, and APKs. Schedule automatic backups, restore apps with data, and transfer backups between devices. Supports cloud storage and local backups. Works without root but enhanced with root.

- **[OAndBackupX](https://github.com/machiav3lli/oandbackupx)**  
  *Platforms: Android (root required)*  
  Backup tool for rooted devices. Backup and restore apps with data, system apps, and external data. Supports batch operations, scheduling, and encryption. Fork of the original OAndBackup with modern UI.

- **[Titanium Backup](https://www.titaniumtrack.com)**  
  *Platforms: Android (root required)*  
  Classic backup tool for rooted devices. Backup and restore apps, system apps, and data. Freeze/unfreeze apps, multi-user support, and cloud sync.

- **[Neo Backup](https://github.com/NeoApplications/Neo-Backup)**  
  *Platforms: Android (root required)*  
  Modern fork of OAndBackupX. Backup/restore apps with data, batch operations, and encryption. Material design and improved performance.

### Customization

- **[Substratum](https://substratum.io)**  
  *Platforms: Android (root required)*  
  Theme engine for Android. Apply custom themes to system UI and apps. Requires root or Samsung theme engine. Extensive theme collection available.

- **[Swift Black](https://play.google.com/store/apps/details?id=com.project.swiftblack)**  
  *Platforms: Android*  
  True black theme for AMOLED displays. Forces apps to use dark theme where possible. Saves battery and reduces eye strain.

- **[Chroma](https://play.google.com/store/apps/details?id=com.jahirfiquitiva.chroma)**  
  *Platforms: Android*  
  Icon pack manager and customizer. Apply multiple icon packs, customize icons individually, and supports various launchers.

- **[Fluid Navigation Gestures](https://play.google.com/store/apps/details?id=de.dennismaus.fluid)**  
  *Platforms: Android*  
  Custom gesture navigation for Android. Add custom gestures, customize sensitivity, and replace stock navigation. Works with or without root.

---

## 🎮 Gaming & Performance

Tools for gaming optimization and performance monitoring.

### Gaming Tools

- **[Game Turbo](https://github.com/tytydraco/GameTurbo)**  
  *Platforms: Android*  
  Performance booster for gaming. Optimizes device performance for games by managing CPU/GPU frequencies, clearing background processes, and disabling battery optimizations. Supports custom profiles for different games.

- **[GFX Tool](https://gfxtool.app)**  
  *Platforms: Android*  
  Graphics optimization tool for games like PUBG Mobile. Adjust resolution, FPS, graphics quality, and other graphics settings. Works by modifying game configuration files. Can improve performance on lower-end devices.

- **[Game Booster](https://play.google.com/store/apps/details?id=com.smartgamingg.gamebooster)**  
  *Platforms: Android*  
  Optimize device for gaming performance. Boost memory, clear background processes, and optimize network. Simple one-tap boosting.

- **[Purple Drank](https://github.com/MatteCarra/PurpleDrank)**  
  *Platforms: Android (root required)*  
  CPU governor control tool. Manage CPU frequencies and governor settings for performance or battery. Advanced CPU tuning for power users.

### Performance Monitoring

- **[Performance Monitor](https://github.com/tytydraco/PerformanceMonitor)**  
  *Platforms: Android*  
  System performance monitoring tool. Displays real-time CPU, GPU, memory, and network usage. Overlay support for monitoring while gaming. Helps identify performance bottlenecks.

- **[GPU Info](https://play.google.com/store/apps/details?id=com.eivaa.gpuinfo)**  
  *Platforms: Android*  
  GPU information and monitoring tool. Display GPU specs, real-time usage, and temperature. Useful for monitoring GPU performance during gaming.

- **[Battery Monitor](https://play.google.com/store/apps/details?id=com.larry.batterymanager)**  
  *Platforms: Android*  
  Comprehensive battery monitoring and analysis. Track battery usage, health, and charging patterns. Helps identify battery-draining apps.

---

## 📊 System Monitoring

Monitor device performance and resources.

### System Information

- **[CPU-Z](https://www.cpuid.com/softwares/cpu-z.html)**  
  *Platforms: Android, Windows*  
  System information and hardware monitoring. Displays CPU details, GPU info, battery status, sensors, and system specs. Great for checking device specifications and monitoring hardware performance. Free and ad-free.

- **[DevCheck](https://play.google.com/store/apps/details?id=com.spirityoutube.devcheck)**  
  *Platforms: Android*  
  Comprehensive device information and hardware details. Shows CPU, GPU, RAM, storage, battery, sensors, and network info. Includes dashboard with real-time monitoring. Root features for advanced system information.

- **[3C Toolbox](https://play.google.com/store/apps/details?id=ccc71.at.free)**  
  *Platforms: Android*  
  System monitoring and optimization tool. CPU governor control, app manager, file manager, network monitor, and battery saver. Root features include app freezing, backup/restore, and system app management.

- **[AIDA64](https://www.aida64.com)**  
  *Platforms: Android, Windows*  
  System information and diagnostic tool. Hardware detection, benchmark testing, and sensor monitoring. Professional-grade system analysis.

### Real-time Monitoring

- **[System Monitor](https://play.google.com/store/apps/details?id=com.gmail.heagoo.app.smon)**  
  *Platforms: Android*  
  Real-time system monitoring with overlay. CPU, memory, network, and battery monitoring in floating window. Customizable and lightweight.

- **[TinyCore](https://play.google.com/store/apps/details?id=com.gigadriftgroup.tinycore)**  
  *Platforms: Android*  
  Minimal system monitor with floating widgets. CPU, RAM, battery, and network monitoring. Highly customizable and lightweight.

- **[Monitor for System](https://play.google.com/store/apps/details?id=com.ajinath.monitor)**  
  *Platforms: Android*  
  System monitoring with notification bar display. CPU, RAM, battery, and temperature monitoring. Background monitoring with history.

---

## 🔐 Security & Privacy

Enhance device security and protect your privacy.

### Security Apps

- **[Bitwarden](https://bitwarden.com)**  
  *Platforms: Android, iOS, Windows, macOS, Linux, Browser*  
  Open-source password manager. Secure password storage, auto-fill, and cross-platform sync. Free tier available with unlimited devices.

- **[Authenticator](https://authenticator.app)**  
  *Platforms: Android, iOS, Web*  
  Two-factor authentication app. TOTP, HOTP, and secure cloud backup. Works with most 2FA services. Open-source and secure.

- **[Keepass2Android](https://github.com PhilippC/keepass2android)**  
  *Platforms: Android*  
  Keepass password manager for Android. Secure database storage, keyboard integration, and cloud sync. Supports all Keepass features.

- **[Orbot](https://guardianproject.info/apps/orbot)**  
  *Platforms: Android*  
  Tor proxy for Android. Route traffic through Tor network for anonymity. Works with other apps for Tor-enabled browsing and communication.

- **[Signal](https://signal.org)**  
  *Platforms: Android, iOS, Desktop*  
  Secure messaging app with end-to-end encryption. Voice calls, video calls, and group messaging. Open-source and privacy-focused.

### Privacy Tools

- **[Orfox](https://guardianproject.info/apps/orfox)**  
  *Platforms: Android*  
  Tor-based browser for Android. Private browsing with Tor network integration. Focused on privacy and anonymity.

- **[Privacy Browser](https://www.stoutner.com/Privacy-Browser/)**  
  *Platforms: Android*  
  Privacy-focused web browser. Blocks trackers, ads, and clears data on exit. Open-source with extensive privacy features.

- **[DuckDuckGo Browser](https://duckduckgo.com/app)**  
  *Platforms: Android, iOS*  
  Privacy-focused browser from DuckDuckGo. Blocks trackers, provides privacy grades, and uses DuckDuckGo search by default.

- **[Bromite](https://www.bromite.org)**  
  *Platforms: Android*  
  Privacy and security-focused browser based on Chromium. Built-in ad blocking, tracking protection, and security enhancements.

---

## 📱 Communication & Messaging

Communication apps and messaging tools.

### Messaging Apps

- **[Telegram](https://telegram.org)**  
  *Platforms: Android, iOS, Desktop, Web*  
  Cloud-based messaging with strong security. End-to-end encrypted secret chats, large file sharing, and extensive bot ecosystem. Cross-platform sync.

- **[Signal](https://signal.org)**  
  *Platforms: Android, iOS, Desktop*  
  Secure messaging with end-to-end encryption. Voice/video calls, group chats, and file sharing. Open-source and privacy-focused.

- **[Element](https://element.io)**  
  *Platforms: Android, iOS, Desktop, Web*  
  Matrix-based messaging app. End-to-end encryption, federated network, and group messaging. Open-source and decentralized.

- **[Wire](https://wire.com)**  
  *Platforms: Android, iOS, Desktop, Web*  
  Secure messaging with end-to-end encryption. Voice/video calls, file sharing, and collaboration features. Privacy-focused.

### SMS & Phone

- **[QKSMS](https://github.com/moezbhatti/qksms)**  
  *Platforms: Android*  
  Beautiful, open-source SMS app. Material design, blocked messaging, and scheduling. Clean interface with essential features.

- **[Pulse SMS](https://messenger.klinkerapps.com)**  
  *Platforms: Android, Web*  
  Feature-rich SMS app with web sync. Group messaging, scheduled messages, and blacklisting. Cross-platform support.

- **[Google Voice](https://voice.google.com)**  
  *Platforms: Android, iOS, Web*  
  Google's phone service. Voicemail, text messaging, and call forwarding. US phone number and integration with Google services.

---

## 🌐 Browsing & Web Tools

Web browsers and internet tools.

### Web Browsers

- **[Firefox](https://www.mozilla.org/firefox)**  
  *Platforms: Android, iOS, Desktop*  
  Privacy-focused web browser. Tracking protection, enhanced extensions, and sync across devices. Open-source and customizable.

- **[Brave](https://brave.com)**  
  *Platforms: Android, iOS, Desktop*  
  Privacy and security-focused browser. Built-in ad blocking, tracking protection, and Brave Rewards. Fast and lightweight.

- **[Vivaldi](https://vivaldi.com)**  
  *Platforms: Android, Desktop*  
  Feature-rich browser with customization. Tab management, notes, and productivity features. Built by former Opera developers.

- **[Kiwi Browser](https://kiwibrowser.com)**  
  *Platforms: Android*  
  Chrome-based browser with extensions. Supports Chrome extensions, ad blocking, and customization. Fast and feature-rich.

### Browser Tools

- **[uBlock Origin](https://github.com/gorhill/uBlock)**  
  *Platforms: Android (via Kiwi/Firefox), Desktop*  
  Efficient ad blocker. Blocks ads, trackers, and malware domains. Lightweight and fast.

- **[Privacy Badger](https://privacybadger.org)**  
  *Platforms: Android (via Firefox), Desktop*  
  Tracker blocker from EFF. Learns to block invisible trackers. Privacy-focused and effective.

- **[HTTPS Everywhere](https://www.eff.org/https-everywhere)**  
  *Platforms: Android (via Firefox), Desktop*  
  Encrypts web connections. Forces HTTPS on supported websites for better security.

---

## 📸 Media & Photography

Camera and photo editing tools.

### Camera Apps

- **[Open Camera](https://opencamera.org.uk)**  
  *Platforms: Android*  
  Open-source camera app. Manual controls, focus modes, and RAW support. Extensive features for photography enthusiasts.

- **[GCam](https://www.celsoazevedo.com/android/cameras)**  
  *Platforms: Android*  
  Google Camera ports. Improved image processing, HDR+, and night sight. Better photos on supported devices.

- **[ProCamera](https://www.procamera-app.com)**  
  *Platforms: Android, iOS*  
  Professional camera app. Manual controls, RAW support, and advanced editing. For serious photographers.

### Photo Editing

- **[Snapseed](https://snapseed.com)**  
  *Platforms: Android, iOS*  
  Google's photo editing app. Professional editing tools, filters, and RAW support. Free and feature-rich.

- **[Adobe Lightroom](https://www.adobe.com/products/photoshop-lightroom)**  
  *Platforms: Android, iOS, Desktop*  
  Professional photo editing and organization. RAW editing, presets, and cloud sync. Free tier available.

- **[GIMP](https://www.gimp.org)**  
  *Platforms: Android (via Termux), Windows, macOS, Linux*  
  Professional image editor. Layer-based editing, filters, and extensive tools. Open-source Photoshop alternative.

---

## 🎵 Audio & Music

Music players and audio tools.

### Music Players

- **[Vanilla Music](https://github.com/vanilla-music/vanilla)**  
  *Platforms: Android*  
  Open-source music player. Clean interface, gapless playback, and EQ. Lightweight and customizable.

- **[Poweramp](https://powerampapp.com)**  
  *Platforms: Android*  
  Powerful music player. Advanced features, EQ, and customization. One of the most popular Android music players.

- **[Symphony](https://symphony.music)**  
  *Platforms: Android*  
  Modern music player with Material Design. Clean interface, gapless playback, and smart playlists.

- **[Spotify](https://spotify.com)**  
  *Platforms: Android, iOS, Desktop*  
  Popular music streaming service. Large library, playlists, and podcast integration. Free with ads or premium subscription.

### Audio Tools

- **[Equalizer FX](https://play.google.com/store/apps/details?id=com.devdj.equalizer)**  
  *Platforms: Android*  
  Audio equalizer with presets. Bass boost, virtualizer, and custom EQ. Works with most music players.

- **[Record MP3](https://play.google.com/store/apps/details=com.besttoolscorporation.mp3recorder)**  
  *Platforms: Android*  
  Voice recorder with MP3 output. High-quality recording, cloud backup, and editing features.

---

## 📚 Reading & E-books

Reading apps and e-book tools.

### E-book Readers

- **[Moon+ Reader](https://www.moondreamsoftware.com)**  
  *Platforms: Android*  
  Feature-rich e-book reader. Multiple formats, customization, and cloud sync. One of the most popular Android e-book apps.

- **[Aldiko](https://www.aldiko.com)**  
  *Platforms: Android*  
  E-book reader with library features. EPUB, PDF support, and library management. Good for casual readers.

- **[FBReader](https://fbreader.org)**  
  *Platforms: Android, iOS, Desktop*  
  Open-source e-book reader. Multiple formats, library management, and OPDS catalog support. Cross-platform sync.

- **[Kindle](https://www.amazon.com/kindle)**  
  *Platforms: Android, iOS, Desktop*  
  Amazon's e-book reader. Kindle store integration, Whispersync, and library management. Good for Kindle users.

---

## 🛠️ Development Tools

Tools for Android development and programming.

### IDEs & Editors

- **[AIDE](https://www.android-ide.com)**  
  *Platforms: Android*  
  Android IDE for developing Android apps on Android. Create, compile, and debug apps directly on device. Supports Java and C++.

- **[Pydroid 3](https://pydroid3.ide)**  
  *Platforms: Android*  
  Python IDE for Android. Python 3 interpreter, libraries, and development tools. Great for Python development on mobile.

- **[Dcoder](https://dcoder.ide)**  
  *Platforms: Android*  
  Mobile IDE for multiple languages. C, C++, Java, Python, and more. Code compilation and debugging on device.

- **[Acode](https://acode.foxdebug.com)**  
  *Platforms: Android*  
  Lightweight code editor. Syntax highlighting, multiple languages, and file management. Good for editing code on the go.

### Development Tools

- **[Scrcpy](https://github.com/Genymobile/scrcpy)**  
  *Platforms: Android, Windows, macOS, Linux*  
  Display and control Android device from computer. High-performance screen mirroring with control. Great for development and testing.

- **[ADB AppControl](https://adbappcontrol.com)**  
  *Platforms: Windows*  
  ADB GUI tool for managing Android devices. Install/uninstall apps, file transfer, and device management. User-friendly ADB interface.

- **[Platform Tools](https://developer.android.com/studio/releases/platform-tools)**  
  *Platforms: Windows, macOS, Linux*  
  Official Android platform tools. ADB, fastboot, and other development tools. Essential for Android development.

---

## 🧪 Testing & Debugging

Tools for testing and debugging Android apps.

### Testing Tools

- **[ADB Shell](https://developer.android.com/studio/command-line/adb)**  
  *Platforms: All platforms*  
  Command-line tool for debugging. Access device shell, run commands, and debug apps. Essential development tool.

- **[Scrcpy](https://github.com/Genymobile/scrcpy)**  
  *Platforms: Windows, macOS, Linux*  
  Screen mirroring and control. Display device screen on computer and control with keyboard/mouse. Great for testing.

- **[Android Studio](https://developer.android.com/studio)**  
  *Platforms: Windows, macOS, Linux*  
  Official Android IDE. App development, debugging, and testing. Complete development environment.

### Debugging Tools

- **[Logcat Viewer](https://play.google.com/store/apps/details?id=com.elyses.logcatviewer)**  
  *Platforms: Android*  
  View and filter Android logs. Monitor app logs, filter by tag/priority, and save logs. Good for debugging on device.

- **[Bugjaeger](https://play.google.com/store/apps/details?id=com.ninjaoneapps.bugjaeger)**  
  *Platforms: Android*  
  ADB debugging tool for Android. View logs, manage apps, and device information. Remote debugging without computer.

---

## 📋 Notes & Documentation

Note-taking and documentation tools.

### Note Apps

- **[Joplin](https://joplinapp.org)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Open-source note-taking app. Markdown support, end-to-end encryption, and sync. Cross-platform note management.

- **[Standard Notes](https://standardnotes.org)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Encrypted note-taking app. Simple interface, end-to-end encryption, and extended editors. Privacy-focused.

- **[Markor](https://gsantner.net/project/markor/)**  
  *Platforms: Android*  
  Markdown editor for Android. Note-taking, to-do lists, and document editing. Open-source and lightweight.

- **[Obsidian](https://obsidian.md)**  
  *Platforms: Android, iOS, Windows, macOS, Linux*  
  Knowledge base app. Markdown notes, linking, and graph view. Great for personal knowledge management.

---

## 🔧 Utility & Miscellaneous

Miscellaneous utility tools and apps.

### Utilities

- **[QR Code Reader](https://play.google.com/store/apps/details?id=com.teacapps.barcodescanner)**  
  *Platforms: Android*  
  QR code and barcode scanner. Scan various codes, create QR codes, and history. Fast and accurate.

- **[Speedtest by Ookla](https://www.speedtest.net)**  
  *Platforms: Android, iOS, Web*  
  Internet speed test. Test download/upload speeds, latency, and packet loss. Popular and reliable.

- **[WiFi Analyzer](https://play.google.com/store/apps/details?id=com.farproc.wifi.analyzer)**  
  *Platforms: Android*  
  Analyze WiFi networks. Channel analysis, signal strength, and network optimization. Great for improving WiFi performance.

- **[Compass](https://play.google.com/store/apps/details?id=com.dd.compass)**  
  *Platforms: Android*  
  Digital compass app. GPS coordinates, altitude, and direction. Useful for navigation and outdoor activities.

### System Utilities

- **[Quick Settings](https://play.google.com/store/apps/details?id=com.quicktoggles.coldspark)**  
  *Platforms: Android*  
  Quick settings editor. Customize quick settings panel, add tiles, and organize toggles. Enhanced quick settings access.

- **[Volume Button](https://play.google.com/store/apps/details?id=com.jeffboody.VolumeButton)**  
  *Platforms: Android*  
  Customize volume button behavior. Change volume steps, camera actions, and button remapping. Enhanced volume control.

- **[Screen Rotation](https://play.google.com/store/apps/details?id=com.frozenfruits.stupidscreentimer)**  
  *Platforms: Android*  
  Control screen rotation. Force landscape/portrait, auto-rotate toggle, and per-app settings. Better rotation control.

---

## 📌 Notes

- Apps listed here may change or update frequently
- Some features may differ depending on Android version
- Always download apps from official sources
- Root-required apps need proper setup and understanding of risks
- Check app permissions before installation
- Regular backups are recommended before system modifications
- Stay informed about security updates and vulnerabilities

---

## 🛡️ Safety & Security

### General Safety Tips

- Always download apps from official sources (Google Play, F-Droid, official websites)
- Check app permissions before installing
- Read user reviews and check app ratings
- Keep apps and system updated with security patches
- Use reputable security apps and scan for malware
- Be cautious with apps requiring unnecessary permissions

### Root Safety

- Understand the risks of rooting before proceeding
- Backup your device before rooting
- Use trusted root methods and tools
- Keep system backups after rooting
- Be careful with root apps and system modifications
- Understand that rooting may void warranty

### Privacy Best Practices

- Use VPN services when on public networks
- Enable two-factor authentication where available
- Use strong, unique passwords with a password manager
- Review app permissions regularly
- Use privacy-focused browsers and DNS services
- Be cautious with data sharing and permissions

---

## 📊 Legend

🟢 Stable - Actively maintained and reliable

🟡 Good - Generally good with some limitations

🔴 Root Required - Needs root access

🆓 Free - Free to use with optional premium

💎 Premium - Paid service required

🔒 Privacy - Privacy-focused

🌐 Open Source - Open-source software

⚠️ Caution - Use with caution

---

<div align="center">

# 📱 Android Tools & System Utilities

**Curated collection for power users.**

**Total Tools: 100+ | Categories: 20+ | Last Updated: August 2026**

</div>

<p align="center">
  <i>⚠️ Use responsibly and respect your device warranty</i>
</p>

<p align="center">
  <i>🛡️ Safety First • 🔒 Privacy Protected • 📚 Educational Purpose</i>
</p>
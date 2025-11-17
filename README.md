# troubleshooting-case-library
A collection of real-world troubleshooting cases documented for IT Support practice, learning, and reference.
# Troubleshooting Case Library

A curated collection of real-world troubleshooting cases based on hands-on IT Support experience.  
Each case includes the issue, root cause, diagnostic steps, and final resolution.  
Designed for training, documentation practice, and interview demonstration.

---

## Case 01 — Laptop stuck at boot logo
**Issue:** Device freezes at manufacturer logo during startup  
**Root Cause:** Corrupted boot record  
**Diagnostics:**
1. Hard reboot attempted  
2. Entered Windows Recovery Environment  
3. Ran Startup Repair  
**Resolution:** Boot files automatically repaired using Startup Repair

---

## Case 02 — WiFi connected but no internet  
**Issue:** Network connected but cannot access web pages  
**Root Cause:** DNS resolution failure  
**Diagnostics:**
1. Ping router gateway (192.168.x.x)  
2. Ping external IP (8.8.8.8)  
3. Change DNS settings  
**Resolution:** Switched DNS to Google Public DNS

---

## Case 03 — Printer not detected over network  
**Issue:** Users unable to see shared printer  
**Root Cause:** Printer lost DHCP lease  
**Diagnostics:**
1. Checked printer IP configuration  
2. Verified router DHCP table  
3. Reassigned static IP  
**Resolution:** Set static IP and reconnected printer to network

---

## Case 04 — Slow Windows performance  
**Issue:** System lag and frequent freezing  
**Root Cause:** Disk fragmentation + outdated drivers  
**Diagnostics:**
1. Checked Task Manager  
2. Checked disk SMART status  
3. Updated drivers  
**Resolution:** Reinstalled OS, updated drivers, and optimized startup apps

---

## Case 05 — Application won't launch  
**Issue:** Program closes immediately after opening  
**Root Cause:** Corrupted config files  
**Diagnostics:**
1. Checked Event Viewer  
2. Reinstalled application  
3. Cleared config/cache  
**Resolution:** Deleted config folder and reinstalled successfully

---

More cases coming soon.

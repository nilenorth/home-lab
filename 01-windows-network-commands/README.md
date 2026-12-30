# Windows Network Commands

## Goal
Learn how to check a network connection and find where a problem is.

## Steps
1. `ipconfig` - found my IP address and my router's address
2. `ping 192.168.1.1` - checked my home network
3. `ping 8.8.8.8` - checked the internet
4. `ping google.com` - checked DNS
5. `tracert -4 8.8.8.8` - saw the path to Google (10 hops)
6. `nslookup google.com` - asked DNS for the IP address
7. Event Viewer - looked for errors on my PC

## Results
All pings got 4 out of 4 replies, so my network, internet, and DNS were working.

**Router ping:**

<img width="491" height="271" alt="1-router-ping" src="https://github.com/user-attachments/assets/66a92697-4379-4d47-939a-f7336d8a2f58" />

**Internet and DNS ping:**

<img width="537" height="420" alt="2-google-ping" src="https://github.com/user-attachments/assets/f75f5c8f-3e51-4bdd-a151-8bae05427c64" />

## Problem I found and fixed
- **Problem:** Bluetooth was not working on my PC
- **Event Viewer:** Event ID 17, the Bluetooth adapter failed
- **Device Manager:** Generic Bluetooth Adapter, Code 43
- **Tried first:** uninstalled the device and scanned for it again. It came back with the same error.
- **Cause:** most likely Windows was using a generic driver instead of the right one
- **Fix:** used the hardware ID to find out it was a MediaTek RZ616, then installed the Bluetooth driver from MSI's website
- **Result:** the error is gone and the adapter shows the right name

**Before:**

<img width="610" height="364" alt="3-code-43-before" src="https://github.com/user-attachments/assets/7016de2f-35b2-4bdf-b909-b01249413560" />

**After:**

<img width="380" height="142" alt="4-rz616-after" src="https://github.com/user-attachments/assets/910df2b9-fa3a-4237-a9fd-a6c19eb42c66" />

## What I learned
- Ping the router, then 8.8.8.8, then google.com. The first one that fails usually shows where the problem is.
- If 8.8.8.8 works but google.com can't be found, it's DNS.
- `* * *` in tracert is normal if later hops still answer.
- "Generic" in Device Manager can mean Windows is using a basic driver, not the right one for that part.
- I got confused by the top address in nslookup. I thought it was my PC, but it's the DNS server, which is usually the router at home.

## What I learned
- Ping the router, then 8.8.8.8, then google.com. The first one that fails usually shows where the problem is.
- If 8.8.8.8 works but google.com can't be found, it's DNS.
- `* * *` in tracert is normal if later hops still answer.

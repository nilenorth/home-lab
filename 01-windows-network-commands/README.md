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

## Problem I found and fixed
- **Problem:** Bluetooth was not working on my PC
- **Event Viewer:** Event ID 17, the Bluetooth adapter failed
- **Device Manager:** Generic Bluetooth Adapter, Code 43
- **Tried first:** uninstalled the device and scanned for it again. It came back with the same error.
- **Cause:** Windows was using a generic driver instead of the right one
- **Fix:** used the hardware ID to find out it was a MediaTek RZ616, then installed the Bluetooth driver from MSI's website
- **Result:** the error is gone and Bluetooth works

## What I learned
- Ping the router, then 8.8.8.8, then google.com. The first one that fails usually shows where the problem is.
- If 8.8.8.8 works but google.com can't be found, it's DNS.
- `* * *` in tracert is normal if later hops still answer.

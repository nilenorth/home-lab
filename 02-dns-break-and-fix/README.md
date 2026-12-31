# Break and Fix DNS on Ubuntu

## Goal
Break DNS on purpose in my Ubuntu virtual machine, find the cause, and fix it.

## Steps
1. `ping -c 4 8.8.8.8` and `ping -c 4 google.com` - made sure both worked first
2. `sudo resolvectl dns enp0s3 192.0.2.1` - set a fake DNS server to break it
3. Ran both pings again to see what failed
4. `resolvectl status enp0s3` - checked which DNS server it was using
5. `sudo systemctl restart NetworkManager` - fixed it
6. Ran both pings again to make sure it worked

**Before (working):**

<img width="704" height="559" alt="1-before-working" src="https://github.com/user-attachments/assets/8a8cf15a-5d0f-46ab-92a0-baecf53f3392" />


## Problem I found and fixed
- **Problem:** websites would not open by name
- **What I checked:** 8.8.8.8 worked, but google.com said "Temporary failure in name resolution"
- **Cause:** the DNS server was set to 192.0.2.1, which does not answer
- **Fix:** restarted NetworkManager so it got the right DNS server again
- **Result:** google.com got 5 out of 5 replies

**Broken:**

<img width="605" height="365" alt="2-dns-broken" src="https://github.com/user-attachments/assets/cccb83a9-d6b4-47dd-b8af-02d5c796c969" />


**The cause:**

<img width="768" height="232" alt="3-wrong-dns-server" src="https://github.com/user-attachments/assets/239ce932-bb2c-4ca3-9fb2-3edb06b33586" />

**Fixed:**

<img width="785" height="374" alt="4-dns-fixed" src="https://github.com/user-attachments/assets/23c7fcc3-167d-4b0c-9efa-235008ef7f91" />


## What I learned
- If an IP works but a name does not, it's DNS.
- Check which DNS server is being used before trying to fix it.
- I typed `resolvect1` with a number 1 instead of `resolvectl` with an L. "Command not found" usually means a typo.
- I did it a second time from memory with a different fake DNS server, and fixed it without help.

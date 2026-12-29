Dr Transfer 0.27 — laptop hotspot + QR

INSTALL BOTH UPDATES
Windows: Windows\DrTransfer-Windows-0.27.exe
Android: Android\DrTransfer-0.27.apk (Android 7/API 24 and newer)

1. Open the Windows app and click Hotspot + QR in the top action bar.
2. Wait for Windows to start Mobile hotspot and display its QR.
3. On the phone, open Receive > Scan the other phone's QR, or use the optional
   Connect phones first > Scan QR action, then scan the laptop screen.
4. Approve Android's Wi-Fi connection prompt if shown. The app joins the laptop
   hotspot using the QR credentials, finds the laptop gateway, and pairs using
   the laptop certificate fingerprint from the same QR.
5. Select files on either device and send. The receiver still approves files.
6. End connection on the phone or End phone connection in Windows Receive to
   finish the session. The app stops a laptop hotspot that it created. Closing
   Windows normally also stops its hotspot. Transfer completion keeps it open
   so you can send more files.

No common Wi-Fi network or typed hotspot password is needed for this option.
Windows Mobile hotspot must be supported and allowed by the Wi-Fi adapter,
driver and Windows policy. Some Windows configurations require an active network
connection before they permit Mobile hotspot. Unsupported configurations show
the native operation failure instead of a QR for a network that did not start.
The app preserves a hotspot that was already enabled before Dr Transfer used it.
Allow Dr Transfer through Windows Firewall if Windows requests network access.

The existing Receive > Show QR option still pairs over an existing common LAN.
Use Hotspot + QR for automatic laptop-network creation and joining.

Validation: native Windows hotspot start and stop passed on this PC; QR payloads
were decoded by ZXing; Windows transfer/approval/resume/integrity checks and
minimum window layout checks passed; Android 7 join/startup checks passed.
Android APK was built and signed. No physical phone was connected in this session,
so laptop-to-phone Wi-Fi joining still needs testing on the user's devices.

Source and dependency licenses are included. Windows native hotspot bridge:
https://learn.microsoft.com/en-us/uwp/api/windows.networking.networkoperators.networkoperatortetheringmanager

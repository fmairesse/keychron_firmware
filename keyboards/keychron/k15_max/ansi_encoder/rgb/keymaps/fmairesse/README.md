## Swapping Right Cmd and Right Option

To swap your Right Command and Right Option keys using hidutil and make the setting persistent across reboots and new sessions, follow these two steps: test the command interactively, then set up a LaunchAgent to apply it automatically at login.

### Step 1: Test the key swap in Terminal
Run the following command in your Terminal to immediately swap the right Command (0x7000000e7) and right Option (0x7000000e6) keys:
```
hidutil property --set '{"UserKeyMapping":[
  {"HIDKeyboardModifierMappingSrc":0x7000000e7,"HIDKeyboardModifierMappingDst":0x7000000e6},
  {"HIDKeyboardModifierMappingSrc":0x7000000e6,"HIDKeyboardModifierMappingDst":0x7000000e7}
]}'
```
Note: Test your keys now to ensure they behave the way you want. If you ever want to reset them back to default during your current session, you can run:
```
hidutil property --set '{"UserKeyMapping":[]}'
```

---

### Step 2: Make the setting persistent across sessions
Because hidutil settings reset when you restart your Mac, you need to create a LaunchAgent that executes this command automatically every time you log in.

Open Terminal and create a new plist file using nano (or your preferred text editor):
```
nano ~/Library/LaunchAgents/com.user.keyremap.plist
```

Paste the following XML content into the file:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.keyremap</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/hidutil</string>
        <string>property</string>
        <string>--set</string>
        <string>{"UserKeyMapping":[{"HIDKeyboardModifierMappingSrc":0x7000000e7,"HIDKeyboardModifierMappingDst":0x7000000e6},{"HIDKeyboardModifierMappingSrc":0x7000000e6,"HIDKeyboardModifierMappingDst":0x7000000e7}]}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

Save and exit

Load the LaunchAgent so it takes effect immediately and on future logins:
```
launchctl load ~/Library/LaunchAgents/com.user.keyremap.plist
```

Your right Command and right Option keys will now stay swapped across reboots and new login sessions.

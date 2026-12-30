# Run Claude Desktop as the separate user 'claude-ai' on Debian 13, with its window and sound in the main user's session, launched from an icon. Tested on GNOME (GNOME Keyring).

**The idea was to run Claude Desktop as a separate user, so that it can't read my local files and stays isolated from my own account, which also has sudo rights. Claude Desktop tends to act more on its own**

**Claude Desktop has access to my sound and microphone and can draw its own windows on my Wayland session, but it cannot see the windows of my other open applications. It can still read the clipboard while its window is focused.**

**Claude Desktop has access to my clipboard: it can read whatever I copy while its window is active.** ☹️

**It's not perfect, but it's better than a poke in the eye with a sharp stick.** 😏

<br>

## Accounts:
**My account: 'user01'**

**AI account for Claude Desktop: 'claude-ai'**

<br>


## Create the AI user 'claude-ai' with a home directory


### Debian: create the user with a home directory and a shell, without a password

Password login to this account is disabled. Claude Desktop stores its sign-in in GNOME Keyring. The keyring has its own password, which you enter to unlock it when you start the app.

> **Run as `root`**
```bash
adduser --disabled-password --comment "Account For claude-desktop" "claude-ai"
```

```bash
id claude-ai
```

### Test the account

```bash
su - claude-ai
```
```bash
exit
```


### Check the permissions: the home directory must be 700 owner: claude-ai (drwx------)
 
```bash
ls -l /home/
```

<br>


## Run the application under the other account and connect it to your Wayland session and sound

A similar project: <https://github.com/intgr/ego>

> **Run as `root`**
```bash
apt install acl systemd-container xdg-desktop-portal-gtk gnome-keyring wayland-utils pulseaudio-utils
```

## How to install claude-desktop on linux
https://code.claude.com/docs/en/desktop-linux#install


<br>

### Find the UID


```bash
id -u user01
```

### Allow access to the Wayland display

```bash
su - user01
```
> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
setfacl -m u:claude-ai:x /run/user/1003
```

```bash
setfacl -m u:claude-ai:rw /run/user/1003/wayland-0
```

### Allow access to sound and the microphone
> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
setfacl -m u:claude-ai:x /run/user/1003/pulse
```

```bash
setfacl -m u:claude-ai:rw /run/user/1003/pulse/native
```
```bash
exit
```

TEST (must not be 'Permission denied')
> **Run as `root`**
```bash
su - claude-ai
```
> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
test -r /run/user/1003/wayland-0 && test -w /run/user/1003/wayland-0 && echo "wayland OK" || echo "wayland problem with permission"
```
```bash
test -r /run/user/1003/pulse/native && test -w /run/user/1003/pulse/native && echo "sound OK" || echo "sound problem with permission"
```
```bash
exit
```

### A timer is needed because the display and sound permissions are lost

The Wayland socket is created again at every login, without the permission for claude-ai. When a program running under your account loads PulseAudio, it resets the pulse folder to 700 for security reasons.

This creates a timer under your account that reapplies the display and sound permissions every 5 seconds. The timer first starts at login.

> **Run as `root`**

```bash
machinectl shell user01@
```

```bash
mkdir -p ~/.config/systemd/user
```

```bash
cat > ~/.config/systemd/user/claude-ai-sound.service <<'EOF'
[Unit]
Description=Display and sound permissions for the claude-ai account

[Service]
Type=oneshot
LogLevelMax=notice
ExecStart=/usr/bin/setfacl -m u:claude-ai:x %t
ExecStart=-/usr/bin/setfacl -m u:claude-ai:rw %t/wayland-0
ExecStart=/usr/bin/setfacl -m u:claude-ai:x %t/pulse
ExecStart=/usr/bin/setfacl -m u:claude-ai:rw %t/pulse/native
EOF
```

```bash
cat > ~/.config/systemd/user/claude-ai-sound.timer <<'EOF'
[Unit]
Description=Watches the display and sound permissions of the claude-ai account

[Timer]
OnCalendar=*:*:0/5
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF
```

```bash
systemctl --user daemon-reload
```

```bash
systemctl --user enable --now claude-ai-sound.timer
```

Check:

```bash
systemctl --user list-timers claude-ai-sound.timer
```
```bash
exit
```
<br>

### Test whether claude-ai can connect to Wayland and PulseAudio. The result is a dump of Wayland and PulseAudio information.


> **Run as `root`**

> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
machinectl shell -E WAYLAND_DISPLAY=/run/user/1003/wayland-0 claude-ai@ /usr/bin/wayland-info
```

```bash
machinectl shell -E PULSE_SERVER=unix:/run/user/1003/pulse/native claude-ai@ /usr/bin/pactl info
```

### Add claude-ai to the render group for access to renderD128
> **Run as `root`**
```bash
usermod -aG render claude-ai
```

Test:
```bash
runuser -u claude-ai -- sh -c 'test -r /dev/dri/renderD128 && test -w /dev/dri/renderD128 && echo OK'
```

### Log in as claude-ai with a full D-Bus session

```bash
machinectl shell claude-ai@
```

```bash
id -un; echo $XDG_RUNTIME_DIR; echo $DBUS_SESSION_BUS_ADDRESS
```

### Start claude-desktop
> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
export WAYLAND_DISPLAY=/run/user/1003/wayland-0 PULSE_SERVER=unix:/run/user/1003/pulse/native XDG_CURRENT_DESKTOP=GNOME; dbus-update-activation-environment --systemd WAYLAND_DISPLAY PULSE_SERVER XDG_CURRENT_DESKTOP; paplay /usr/share/sounds/freedesktop/stereo/complete.oga && claude-desktop --ozone-platform=wayland
```

If problem with gpu use '--disable-gpu' like VM in KVM

```bash
export WAYLAND_DISPLAY=/run/user/1003/wayland-0 PULSE_SERVER=unix:/run/user/1003/pulse/native XDG_CURRENT_DESKTOP=GNOME; dbus-update-activation-environment --systemd WAYLAND_DISPLAY PULSE_SERVER XDG_CURRENT_DESKTOP; paplay /usr/share/sounds/freedesktop/stereo/complete.oga && claude-desktop --ozone-platform=wayland --disable-gpu
```
<img src="images/first-run.png" alt="First run" width="800">

Enter the password for the claude-ai keyring.

<img src="images/keyring.png" alt="Gnome keyring" width="400">

Please be patient; the first launch is slower 😏



If you are logging in using an email address, the MFA code is sent to your email as a URL link.
Open a private browser window, paste the link from the email, and select the option to sign in with a code. Enter the displayed code into the application 😏

<img src="images/first-sign.png" alt="Sign" width="400">

<img src="images/login-code.png" alt="Sign" width="400">

### Check that it runs as claude-ai
> **Run as `root`**
```bash
ps -u claude-ai -o user:20,pid,args
```

### Check what claude-ai can access


```bash
su - claude-ai
```

```bash
ls -l /home/user01/
# ls: cannot open directory '/home/user01/': Permission denied
```

It must not be able to reach data on the disks or other users' folders:

```bash
find /home /root /mnt /media /srv -mindepth 1 -maxdepth 3 -readable -not -path '/home/claude-ai*' 2>/dev/null
```

Which SSH keys does it have?

```bash
ls -la ~/.ssh; echo "SSH_AUTH_SOCK=$SSH_AUTH_SOCK"
```

What is it allowed to do in your graphical session?

```bash
getfacl -p /run/user/* /run/user/*/wayland-0
```

<br>


## Automation: start it from an icon

This replaces logging in through machinectl shell. Lingering starts the claude-ai user manager when the computer boots, so the D-Bus session is always ready. It does not start Claude itself.

> **Run as `root`**
```bash
loginctl enable-linger claude-ai
```

```bash
systemctl --user --machine=claude-ai@.host is-system-running
```

### Create the service that is started by a click

> **Change `/run/user/1003 with user01 UID '#id user01'`**
```bash
cat > /etc/systemd/system/claude-ai-desktop.service <<'EOF'
[Unit]
Description=Starts Claude Desktop as the user claude-ai

[Service]
Type=oneshot
ExecStart=/usr/bin/setfacl -m u:claude-ai:x /run/user/1003
ExecStart=/usr/bin/setfacl -m u:claude-ai:rw /run/user/1003/wayland-0
ExecStart=/usr/bin/setfacl -m u:claude-ai:x /run/user/1003/pulse
ExecStart=/usr/bin/setfacl -m u:claude-ai:rw /run/user/1003/pulse/native
ExecStart=/usr/bin/systemd-run --user --machine=claude-ai@.host --wait --collect --quiet /usr/bin/dbus-update-activation-environment --systemd WAYLAND_DISPLAY=/run/user/1003/wayland-0 PULSE_SERVER=unix:/run/user/1003/pulse/native XDG_CURRENT_DESKTOP=GNOME
ExecStart=/usr/bin/systemd-run --user --machine=claude-ai@.host --collect --quiet /usr/bin/claude-desktop --ozone-platform=wayland
EOF
```

### Reload

```bash
systemctl daemon-reload
```

FIRST CLOSE any claude-desktop that is already running as claude-ai.

Now start the service, which launches claude-desktop as the user claude-ai:

```bash
systemctl start claude-ai-desktop.service
```

### Set up polkit so that 'user01' can start this service

> **Change `user01 with your account`**

```bash
cat > /etc/polkit-1/rules.d/50-claude-ai-desktop.rules <<'EOF'
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.systemd1.manage-units" &&
        action.lookup("unit") == "claude-ai-desktop.service" &&
        action.lookup("verb") == "start" &&
        subject.user == "user01" &&
        subject.local && subject.active) {
        return polkit.Result.YES;
    }
});
EOF
```

### Create the icon

> **Run as `user01`**
```bash
mkdir -p ~/.local/share/applications/

cat > ~/.local/share/applications/claude-ai-desktop.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Claude (claude-ai)
Comment=Claude Desktop as the user claude-ai
Exec=/usr/bin/systemctl start claude-ai-desktop.service
Icon=claude-desktop
Terminal=false
Categories=Utility;
EOF
```

### Run icon 'Claude (claude-ai)'

### Check that it runs as claude-ai

```bash
ps -u claude-ai -o user:20,pid,args
```
<br>
<br>

## Give yourself access to the home directory /home/claude-ai

setfacl is the better choice because the permissions also apply to new files; a group does not solve that.

### Full access for both users, including new files

Copy files there. Moved files keep their original permissions.

> **Change `user01 with your account`**

> **Run as `root`**
```bash
setfacl -R -m u:claude-ai:rwX,d:u:claude-ai:rwX,u:user01:rwX,d:u:user01:rwX /home/claude-ai
```

CHECK:

```bash
getfacl /home/claude-ai
```

One pitfall is the .ssh folder. The SSH daemon checks permissions and could reject keys that have an ACL, so remove the ACL from it again:

```bash
install -d -m 700 -o claude-ai -g claude-ai /home/claude-ai/.ssh
setfacl -R -b /home/claude-ai/.ssh
```

YOU MUST COPY WITH THE '--remove-destination' OPTION TO KEEP THE FILE PERMISSIONS:

EXAMPLE:
```bash
cp --remove-destination "/home/user01/Computer/AI/Claude/Linux-client/Linux-client.txt"  "/home/claude-ai/claude-work/"
```


<br>

### ENJOY 😏
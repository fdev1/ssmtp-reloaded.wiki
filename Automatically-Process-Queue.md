### Introduction
When the **QueueDir** option is enabled in sSMTP-Reloaded's configuration file, any failed messages will be saved in the queue for later sending. The **-q** command-line option is used to process (attempt to send out) all messages in the queue. This article will show you how to configure sSMTP-Reloaded to send these messages automatically at a set interval.

### Running sSMTP-Reloaded as a Daemon
The easiest way to get sSMTP-Reloaded to process the queue automatically is to run sSMTP-Reloaded as a daemon. This can be accomplished by running **ssmtp -q[time]**, where **time** is given as a tagged number, with 's' being seconds, 'm' being minutes,  'h' being  hours,  'd' being days, and 'w' being weeks.  For example, '-q1h30m' or '-q90m' would both set the timeout to one hour thirty minutes. You can run this command from an init script, from your _.bashrc_ file, or by any other means. If this command is run as a regular user sSMTP-Reloaded will only process messages sent by that user, even if you're only using a system-wide configuration.

### Systemd Timers
sSMTP-Reloaded ship with both system-wide and user-wide systemd timer units. These can be enabled with the following commands:
```
# systemctl start ssmtp.timer
# systemctl enable ssmtp.timer
```
Or to start a user timer:
```
$ systemctl --user start ssmtp.timer
$ systemctl --user enable ssmtp.timer
```
By default these timers will fire every 10 mininutes. To configure a custom interval simply run `systemctl edit ssmtp.timer` and type the following on the text editor (adjust the interval as needed):
```
[Timer]
OnUnitActiveSec=1min
```

### NetworkManager
It is possible to configure NetworkManager to process the sSMTP queue immediately after an internet connection is established. This is especially useful for laptops and other mobile devices. To accomplish this add the following script to **/etc/NetworkManager/dispatch.d** (this script will process the system-wide queue as well as any user queues):
```
#!/bin/sh

# Attempt to send queued emails as soon as
# a connection is made.
if [ "$2" == "up" ]; then
  /usr/bin/logger -t "nm-dispatch-script[$$]" "Sending mail upon connection"
  /usr/sbin/ssmtp -q
  for user in $(/bin/cut -d: -f1 /etc/passwd); do
    if [ -e "/home/${user}/.ssmtprc" ]; then
      /usr/bin/logger -t "nm-dispatch-script[$$]" "Sending mail for user ${user}"
      /bin/su "${user}" -c "/usr/sbin/ssmtp -q"
    fi
  done
fi
```
NOTE: If you have a non-standard **home** directory you will need to modify the script accordingly.
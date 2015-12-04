### Introduction
When the **QueueDir** option is enabled in sSMTP-Reloaded's configuration file failed messages will be saved in the queue for later sending. The **-q** command-line option is used to process (attempt to send out) all messages in the queue. This article will show you how to configure sSMTP-Reloaded to send these messages automatically at a set interval.

### Running sSMTP-Reloaded as a Daemon
The easiest way to get sSMTP-Reloaded to process the queue automatically is to run sSMTP-Reloaded as a daemon. This can be accomplished by running **ssmtp -q[time]**, where Time is given as a tagged number, with `s' being seconds, `m' being minutes,  `h' being  hours,  `d' being days, and `w' being weeks.  For example, `-q1h30m' or `-q90m' would both set the timeout to one hour thirty minutes. You can run this command from an init script, from your _.bashrc_ file, or by any other means. If this command is run as a regular user sSMTP-Reloaded will only process messages sent by that user, even if you're only using a system-wide configuration.

### Systemd Timers
sSMTP-Reloaded ship with both system-wide and user-wide systemd timer units. These can be enabled with the following commands:
```
systemctl start ssmtp.timer
systemctl enable ssmtp.timer
```
## Locating ntfy-resources-usage
The default path for ntfy-resources-usage configuration file is located in _/usr/bin/ntfy-resources-usage_.<br>
If it does not exist there, try to [reinstall](Automatic-setup) ntfy-resources-usage or create a new config file manually with the [parameters](#Parameters) below.<br>
Ultimately, you can also try to edit the script itself, which path is by default _/usr/bin/ntfy-resources-usage_. If not there, you can also locate it by executing `whereis ntfy-resources-usage`.<br>
**Note** that editing the script is not recommended and _/etc/ntfy-resources-usage/ntfy-resources-usage.conf_ will overwrite the parameters.

Editing requires root access, which can be achieved by appending `sudo` or `doas` at the start of the editing command or logging as root.

## Parameters
### DEVICE_NAME
DEVICE_NAME is a variable containing the name of your computer which will be sent in the title of the notification. By default, it contains the hostname of your device using the hostname command, `$(hostname)`.
```bash
DEVICE_NAME="DEVICE"
```

### NTFY_TOPIC
NTFY_TOPIC is a variable containing the URI to the ntfy server. By default, it comes with the official server domain, with no topic. Putting a topic is required to send notifications. See how to create a topic in the [usage](Usage) page.
```bash
NTFY_TOPIC="ntfy.sh/notification_topic"
```

### NTFY_PRIORITY
NTFY_PRIORITY is a variable containing the priority level the notifications will be sent. The user can set the app to not get disturbed at a sepecific priority. A lower priority may not distrub the user while a higher level will do.<br>
Levels:
CODENAME | `min` | `low` | `default` | `high` | `urgent`/`max` |
|:------:|:---:|:---:|:-------:|:----:|:------:|
**DETAIL** | *Lowest* | *Low* | *Medium* | *High* | *Highest* |

Lowest level is `min` and highest is `urgent` or `max`.
```bash
NTFY_PRIORITY="low"
```
### RAM_TITLE
RAM_TITLE is a variable containing the title ntfy-resources-usage should send to ntfy.sh when running out of memory. By default, it contains the name of the device and a "Running out of memory" message.
```bash
RAM_TITLE="$DEVICE_NAME: Running out of memory"
```
### DISK_TITLE
DISK_TITLE is a variable containing the title ntfy-resources-usage should send to ntfy.sh when running out of storage. By default, it contains the name of the device and a "Running out of memory" message.
```bash
DISK_TITLE="$DEVICE_NAME: Running out of storage"
```

### RAM_MSG
RAM_MSG is a variable containing the message ntfy-resources-usage should send to ntfy.sh when running out of memory. By default, it contains the name of the device and a "is running out of memory: " which will be folowed by "\[free memory\] out of \[total memory\]"
```bash
RAM_MSG="$DEVICE_NAME is running out of memory: "
```

### DISK_MSG
DISK_MSG is a variable containing the message ntfy-resources-usage should send to ntfy.sh when running out of storage. By default, it contains the name of the device and a "is running out of storage: " which will be folowed by "\[free storage\] out of \[total storage\]"
```bash
DISK_MSG="$DEVICE_NAME is running out of storage: "
```

### MIN_RAM_RATIO
MIN_RAM_RATIO is a variable containing the minimum ratio of free memory out of total memory ntfy-resources-usage needs to send a notification. When the ratio ntfy-resources-usage calculated is lower then MIN_RAM_RATIO, ntfy-resources-usage will send a warning.<br>
The ratio value can be set between 1 and 100.
```bash
MIN_RAM_RATIO="20"
```

### MIN_DISK_RATIO
MIN_DISK_RATIO is a variable containing the minimum ratio of free storage out of total storage ntfy-resources-usage needs to send a notification. When the ratio ntfy-resources-usage calculated is lower then MIN_DISK_RATIO, ntfy-resources-usage will send a warning.<br>
The ratio value can be set between 1 and 100.
```bash
MIN_DISK_RATIO="20"
```

### DELAY_TIME
DELAY_TIME is a variable containing the delay time between resources checks. A higher value means a higher wait time between checks and if too high, the plugin may not report at a convenient time. A lower time means a lower wait time between checks and if too low, the plugin may report too much notifications, leading to ping spam and server abuse.<br>
The time is calculated in seconds, but with the power of math, typing only the minutes can be easily approached.<br>
Either your choice, don't forget to comment and uncomment the necessary variables or else you may end up rewriting unwanted values to the variables. Comments are lines starting with '#'. Removing the '#' is considered uncommenting.
```bash
DELAY_TIME="$((5 * 60))" # for minutes
##  minutes----^   ^---1 minute in seconds #
##  5 times 60 equals 300

#DELAY_TIME="300"        # use only seconds
##  seconds-^                              #
```

### DEBUG
DEBUG is a variable containing a true/false boolean for whether to print debug info or not.<br>
By default it comes commented. If you want to print debug info, uncomment by removing the '#' before 'DEBUG'
```bash
DEBUG="true"
```

For details on how to use ntfy-resources-usage, see the [usage](Usage) wiki page.

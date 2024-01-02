## Installing the app
ntfy.sh is the app responsible for receiving the notifications.<br>
You can get these apps by clicking the buttons below.<br>
<a href="https://play.google.com/store/apps/details?id=io.heckel.ntfy"><img src="https://upload.wikimedia.org/wikipedia/commons/archive/7/78/20220907104001!Google_Play_Store_badge_EN.svg" width="153px" height="auto"></a> <a href="https://f-droid.org/en/packages/io.heckel.ntfy/"><img src="https://upload.wikimedia.org/wikipedia/commons/a/a3/Get_it_on_F-Droid_(material_design).svg" width="153px" height="auto"></a> <a href="https://apps.apple.com/us/app/ntfy/id1625396347"><img src="https://upload.wikimedia.org/wikipedia/commons/archive/3/3c/20170219160110!Download_on_the_App_Store_Badge.svg" width="153px" height="auto"></a>
<!-- Get It On Google Play - https://upload.wikimedia.org/wikipedia/commons/archive/7/78/20220907104001!Google_Play_Store_badge_EN.svg -->
<!-- Get It On F-Droid - https://upload.wikimedia.org/wikipedia/commons/archive/3/3c/20170219160110%21Download_on_the_App_Store_Badge.svg -->
<!-- Download on the App Store - https://upload.wikimedia.org/wikipedia/commons/archive/3/3c/20170219160110!Download_on_the_App_Store_Badge.svg -->

## ntfy.sh on web
ntfy.sh is also available on web: [ntfy.sh/app](https://ntfy.sh/app)

## Subscribing to a topic
Topics are the places where notifications get sent.

To subscribe to a topic, click on "Subscribe to Topic" or the '+' sign, type a name of your topic (it is recommended to use a long random string for privacy reasons) and click the "SUBSCRIBE" button:

![Example](https://i.imgur.com/lv6ra4X.png)

## Running ntfy-resources-usage
Before running, ntfy-resources-usage needs to be configured.<br>
To see how to configure ntfy-resources-usage, check the [configuring](Configuring) wiki page.

### Automatically
If set up correctly, ntfy-resources-usage starts everytime the OS boots because of init service starters like Systemd or OpenRC.

### Manually
ntfy-resources-usage can also be run manually.
Just execute `ntfy-resources-usage`. You can also add `&` at the end to still be able to run commands in the terminal, or append `setsid` to the begining of the program. Note that if you close the shell or terminal, ntfy-resources-usage will be killed when not using setsid.
```bash
# With child process ID
foo$ ntfy-resources-usage &

# With detached process ID
foo$ setsid ntfy-resources-usage
```
*Note: v1.0.2 added auth files. If you use an auth file, it's recommended to set the auth file's read permissions to be available only for the root user and run ntfy-resources-usage as root. For that, you're better off using an init system*

If you have a command-like menu like `dmenu`, you can use that as well so you wouldn't bother with running a terminal. 

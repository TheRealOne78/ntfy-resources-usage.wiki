### Installing with `make`
Installing with `make` is easy as pie, the only command needed is the following:
```sh
root# make install
```

To install the configuration files, use the following command:
```sh
root# make install_config
```

You also have to make sure you install an init service, or else you'll have to start ntfy-resources-usage manually each time you start you boot your computer.
```sh
# For Systemd users
root# make install_systemd

# For OpenRC users
root# make install_openrc
```

To uninstall ntfy-resources-usage, see the [uninstalling](Uninstalling) page.<br>
See how to use ntfy-resources-usage in the [usage](Usage) wiki page.

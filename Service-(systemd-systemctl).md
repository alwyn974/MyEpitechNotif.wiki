# Using a service (systemd/systemctl)

You can setup a service using [systemd](https://doc.ubuntu-fr.org/systemd) to automatically start MyEpitechNotif.

This service can only work if you are already logged and if all the necessary library are installed

## Creating the service
Create a myepitechnotif.service file in **/etc/systemd/system/** with this data
```service
[Unit]
Description=MyEpitechNotif service.
After=network-online.target

[Service]
Type=simple
User=%USER%
Group=%GROUP%
ExecStart=%NPM_PATH% --prefix %PATH% start 

Restart=on-failure

[Install]
WantedBy=multi-user.target
```
You need to change the `%PATH%` by the path of the program (like `/home/pi/MyEpitechNotif`, where MyEpitechNotif is the github project) <br>

You will need to change the `%USER%`, `%GROUP%` by your user and your group <br>

You will also need to change the `%NPM_PATH%` <br>

### Automatic script

You can use the [install-service.sh]() script to automatically create the service with the good path.

It will clone the repository in the actual directory, and then replace all `%VARIABLE%` with the good path using `which`

## Accessing the logs

If you want to access to the service logs use `journalctl -e -u myepitechnotif`
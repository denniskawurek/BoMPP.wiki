If you want to run BoMPP as a Service in background, you can create a service.

Change to the `systemd` directory and create the `.service` file:

```
cd /etc/systemd/system
sudo nano bompp.service
```

Change the following scripts by your needs and paste it to the file.

- `WorkingDirectory` is the directory of your bompp.jar
- `ExecStart` is the command to execute BoMPP. Use only absolute paths here!
- `User & Group` is the user and/or group as which BoMPP shall be executed.
- `StandardInput` and `tty*` lines tell the script on which window it has to be executed. This is necessary if you want to control BoMPP. If it is `tty2` you can access it through `CTRL` + `ALT` + `F2`

```
[Unit]
Description=A XMPP/Jabber client to remotely execute script.
After=network.target

[Service]
WorkingDirectory=/home/dennis/bompp
ExecStart=/usr/lib/jvm/jdk1.8.0_151/jre/bin/java -jar /home/dennis/bompp/bompp.jar -p /home/dennis/bompp_store/
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=bompp
User=dennis
Group=dennis
StandardInput=tty
TTYPath=/dev/tty2
TTYReset=yes
TTYVHangup=yes

[Install]
WantedBy=multi-user.target
```
After this you should reload the daemon.

`sudo systemctl daemon-reload`

Now you can access the bompp service with all known commands like
`sudo service bompp start`

## Troubleshooting

If the service is not starting on boot, you should use the `reenable` command:

`sudo systemctl reenable bompp`
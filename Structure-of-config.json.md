To run the bot you have to create `config.json` file in your storage directory. The `config.json` has two tasks:

1. provide the bots access data
2. provide the available commands

In the following you see an example of the structure.

```
{
	"bot": {
                "jid": "jid@domain.com",
                "pwd": "BetterPasswordThanThis",
                "admin_jid": "adminJID@domain.com",
                "listen_only_admin": true|false,
                "max_threads": "2",
                "queue_size" : "10",
                "enable_xmpp_debug": true|false,
                "notify_admin_on_startup": true|false
	},
	"cmds": [
                {
                 "cmd": "lampp",
                 "exec_type": "",
                 "script": "/home/dennis/scripts/lampp.sh",
                 "description": "Starts lampp"
                }, {
                 "cmd": "say_hi",
                 "exec_type": "python3.5",
                 "script": "/home/dennis/scripts/echo.py",
                 "description": "Echos Hello world."
                }, {
                 "cmd": "show_list",
                 "exec_type": "/opt/lampp/bin/php",
                 "script": "/home/dennis/scripts/show_list.php",
                 "description": "Prints a list."
                }
         ]
}
```

The `bot` object is required. Otherwise you will get an error that you have to define it correctly.
Of course you will not be able to execute scripts if you don't deliver a `cmd` object.

You can leave the `pwd` field away so you'll be asked for the password on startup of the application (**which should be your preferred way**).

However you can add `enable_xmpp_debug` and set it to `true` to enable the XMPP debug mode (provided by Smack). This value is not required! If it is not available debug mode will be disabled.
Dynamic enabling/disabling of the debug mode doesn't work.

The `cmd` object has the following structure:
* `"cmd"` - the command which will be called by the client.
* `"exec_type"` - the type of execution. You can leave it empty when there is no path to a executable or a command to execute the script needed (e.g. if you want to call a bash script).
* `"script"` - the absolute path to the executable.
* `"description"` - will be printed if you call `/commands` or a false command.
* `"notify_admin_on_startup"` - if shall send a message to admin after bot started.
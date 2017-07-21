## Running the Bot as user

The Bot can be run on (e. g.) the system where the service it connects to runs (Murmur) and loaded at boot via Systemd.

### Step-by-step
1. create a user the bot should run with
2. load the bots files in its home (compile) and check if its runnable
3. add a service file under ~/.config/systemd/user and fill it with relevant information (e. g. SomeBot.service):
```
[Unit]
Description="A bot for the local mumble server"
[Service]
ExecStart=%h/bin/cbot %h/SomeBot.cfg             # %h resolves to the users home directory
```

4. add the service to the list of serices started when the user logs in:

    ``systemctl --user enable SomeBot.service``

5. enable lingering mode for the user to start all user services at boot time (this needs ****root**** access):

    ``loginctl enable-linger [your users name]``


### Troubleshooting
When receiving errors concerning DBus. Log into the users account directly not via root or su [username].
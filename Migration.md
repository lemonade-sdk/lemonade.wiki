# Migration


## v9.2.0 - v9.3.0

### Linux

Lemonade 9.2.0 and earlier did not include a service to run `lemonade-server` automatically.

* Users had to start up the `lemonade-server` process manually.
* This implies that the models and engine are stored in the home directory of the user that launched `lemonade-server`.

Versions of lemonade after 9.2.0 include a systemd service that will run `lemonade-server` under a confined environment with a dedicated user.

* systemd will manage the life cycle of the process and restart it.
* The process can not access engines or models in the home directory of your previous user.

**Migration**

* Check where lemonade created the new folders. Take `WorkingDirectory` path from `cat /etc/systemd/system/lemonade-server.service`. So it should be probably /var/lib/lemonade/` or `/opt/var/lib/lemonade/`. Replace `YOUR_WORKING_DIRECTORY` with this path.
* Manually move the engines from `~/.cache/lemonade` to `YOUR_WORKING_DIRECTORY/.cache/lemonade`. `sudo mv ~/.cache/lemonade YOUR_WORKING_DIRECTORY/.cache`
* Manually move the models from `~/.cache/huggingface` to `YOUR_WORKING_DIRECTORY/.cache/huggingface`. `sudo mv ~/.cache/huggingface YOUR_WORKING_DIRECTORY/.cache`
* Lemonade created new lemonade user and group, our moved folders need this as new ownership `sudo chown -R lemonade:lemonade YOUR_WORKING_DIRECTORY`

**Disabling service**

If you would prefer not to use the systemd service you can disable the service with systemctl disable `lemonade-server.service`

**Modifying the service**

If you want to disable confinement rules, change the process or any other settings you can modify the service with `systemctl edit lemonade-server.service` and then restart it with `systemctl restart lemonade-server.service`

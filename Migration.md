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

## v9.3.0 - v9.3.1

### Windows

Lemonade v9.3.1 completely overhauls the support for Ryzen AI SW as we move from RAI 1.6 to 1.7.

**Breaking Changes**

- All `oga-*` recipes have been replaced by a monolithic `ryzenai-llm` recipe (npu vs. hybrid vs. cpu is auto-detected).
- *All* previous `oga-hybrid` and `oga-npu` models are invalidated and no longer supported.
- The `oga-cpu` models are still there, the recipe is just changed to `ryzenai-llm`.


**Migration**

Prior to updating to Lemonade v9.3.1, we suggest removing all RAI 1.6 models. The simplest way to do this is to open the Lemonade App and click the "trash can" delete button next to all downloaded oga-hybrid and oga-npu models. You can also use `lemonade-server list` to see your installed models on the command line and `lemonade-server delete MODEL` to remove a model.

If you've already upgraded to v9.3.1, you can go into your Hugging Face cache directory (which defaults to `~/.cache/huggingface/hub`, where `~` is your home directory). Delete any model folder whose name starts with `models--amd`. You may also want to open your user models file (at `~/.cache/lemonade/user_models.json`) and remove any entry that has an `oga-*` recipe.

**New Models**

Lemonade v9.3.1 provides access to *all* RAI 1.7 NPU and Hybrid models, about 70 total. For support with these models, please file an issue on the [Ryzen AI SW repo](https://github.com/amd/RyzenAI-SW).

## v9.3.x - v9.4.0

### Linux

There is now only a single `.deb` file in each release, `lemonade-server.deb`. This installer includes Lemonade Server as well as the web app.

The electron app is now available as a standalone AppImage. The benefits of this are:
1. The AppImage can be added at any time to a `lemonade-server.deb` install.
2. The AppImage can be installed on a client device, for use with a remote Lemonade Server, without any need to also install Lemonade Server on that client.

`.deb` users migrating to Lemonade v9.4.0 need to first `sudo apt remove lemonade` or `sudo apt remove lemonade-server-minimal`, depending on which `.deb` they had installed previously.
This guide assumes you followed the [installation guide](https://github.com/Xyna-Factory/xyna/wiki/Easy-installation-via-Docker) and have a xyna container running.
The tmp volume of the xyna container will be recreated. All files in the /tmp directory of the xyna container will be
replaced by the files provided by the new image, so make sure you saved all files you want to keep before removing the volume.
Additionally, all containers will be recreated. Files stored on persistent volumes will be available in the new containers.
All files not stored on persistent volumes are no longer available after the update.


**(I)** First, navigate to the directory containing your docker-compose.yml and properties-file.
Then, remove the current deployment
```bash
docker compose down --env-file example.env down
```
Make sure you keep the volumes by calling docker compose down WITHOUT the -v flag.


**(II)** Remove the tmp volume of xyna, so the new delivery item is accessible in the new container. Use the command appropriate to your shell
```bash
#bash
docker volume rm $(basename "`pwd`")_xyna-tmp
```
```powershell
#powershell
docker volume rm "$(Split-Path $(pwd) -Leaf)_xyna-tmp"
```
You can list all volumes using
```bash
docker volume ls
```
The relevant volume has the name of your current directory, followed by `_xyna-tmp`.

**(III)** Update the tag of the xyna and modeller service in example.env. You can find available tags on dockerhub: https://hub.docker.com/u/xynafactory

```bash
XYNA_IMAGE=xynafactory/factory:<NEW_TAG>
MODELLER_IMAGE=xynafactory/modeller:<NEW_TAG>
```

**(IV)** Finally, create the new containers by calling
```bash
docker compose --env-file example.env up -d
```
During startup, the xyna factory reads the old version.xml file from storage/defaultDEFAULT and applies relevant updates.

To update applications, use the new xyna delivery item in the tmp directory of the xyna container. Consult this [guide](https://github.com/Xyna-Factory/xyna/wiki/Working-with-Xyna-in-Docker#installing-xyna-applications) for a detailed walkthrough.
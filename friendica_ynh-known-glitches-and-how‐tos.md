## How-To...

### migrate existing media cache storage from Database to Filesystem:
>_you must be running Friendica 2024.12-1~ynh4 or newer to use these instructions_


* Navigate to the admin panel of your Friendica instance's domain:
>* e.g.,  `https://DOMAIN.TLD/admin/storage`
* Click on `Filesystem`
* In `Storage base path` field, enter full location of path to default friendica_ynh storage folder:
>* `/home/yunohost.app/friendica/storage`
* Click `Save & Use storage backend`
* Connect to your ynh server over ssh
* Run command to open shell as `friendica` user:
** `sudo yunohost app shell friendica`
* Run command to migrate items stored in database to filesystem:
>* `bin/console storage move`

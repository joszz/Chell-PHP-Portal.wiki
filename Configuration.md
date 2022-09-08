# First time setup

When you access Chell for the first time, you will be redirected to a small first time configuration wizard.
A few required fields listed below will be displayed, with additional information;

- **MySQL host**<br />
When using Docker, this has to be the hostname of the container running MySQL. In the example compose file the container's name is "db".
If not running from Docker you can point to an IP/Hostname/URL where the database can be found.

- **MySQL root password**<br />
When using Docker, this has to be the same as the environment variable provided for the database container; "MYSQL_ROOT_PASSWORD".
If not running from Docker make sure the root user is allowed to login from the host that's running Chell.

- **Chell database**<br />
When using Docker, this has to be the same as the environment variable provided for the database container; "MYSQL_DATABASE".

- **Chell database user**<br />
When using Docker, this has to be the same as the environment variable provided for the database container; "MYSQL_USER".

- **Chell database password**<br />
When using Docker, this has to be the same as the environment variable provided for the database container; "MYSQL_PASSWORD".

- **Chell website user**<br />
This is the user that will be initially created. Any name will do which you can remember for login afterwards.

- **Chell website password**<br />
This is the password that will be initially created.

# Additional setup

After first time setup, and logging in, you will be able to setup Chell by going into the hamburger menu and clicking the cog icon.
Most of the configuration is accomponied by a question mark button, giving some explenation of how to use the feature.

# Supported integrations

These external services are currently integrated in Chell

- [Couchpotato](https://couchpota.to//)
- [Docker](https://www.docker.com/)
- [Duo](https://duo.com/)
- [HyperVAdmin](https://github.com/joszz/HyperVAdmin)
- [ImageProxy](https://github.com/willnorris/imageproxy)
- [Jellyfin](https://jellyfin.org/)
- [Kodi](https://kodi.tv/)
- [Motion](https://motion-project.github.io/)
- [PHPSysInfo](http://phpsysinfo.github.io/phpsysinfo/)
- [Pihole](https://pi-hole.net/)
- [Pulseway](https://www.pulseway.com/)
- [QBittorrent](https://www.qbittorrent.org/)
- [Radarr](https://radarr.video/)
- [Redis](https://redis.io/)
- [Remote Control of PSA car](https://github.com/flobz/psa_car_controller)
- [Roborock](https://github.com/rytilahti/python-miio)
- [Sickrage](https://sickrage.github.io/)
- [Sonarr](https://sonarr.tv/)
- SNMP
- [Subsonic](http://www.subsonic.org/pages/index.jsp)
- [Tdarr](https://tdarr.io/)
- [TMDB](https://www.themoviedb.org/)
- [Transmission](https://www.transmissionbt.com/)
- [Verisure](https://github.com/persandstrom/python-verisure)
- [WhatIsMyBrowser](https://www.whatismybrowser.com/)
- [Youless](https://www.youless.nl/)
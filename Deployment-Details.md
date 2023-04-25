# General

This project is currently deployed to outbreakers.xyz

Outbreakers.xyz, the domain, is owned by @HenryHaller, purchased from Namecheap for ~$2/year.
Outbreakers.xyz, the Dokku application, is hosted on a Digital Ocean Droplet, owned by the same. $18/month
The Dokku deployment is running on an Ubuntu VM hosted by Digital Ocean.

For more information on Dokku, please see https://dokku.com/.

In Dokku, this application is named outbreakers. This application uses two Dokku plugins, `letsencrypt` and `postgresql`.

The `letsencrypt` plugin allows this host to maintain a valid TLS certificate. Please see the letsencrypt dokku plugin for more details. The relevant FQDN for the certificate is `outbreakers.xyz`

The `postgresql` plugin allows this host to maintain an instance of postgres (a "service") that is well integrated with Dokku. The service that outbreakers.xyz uses is outbreakersdb. Please see the postgresql plugin documentation for more details.

# Access

This kind of hosting setup allows giving SSH access at two levels, Root and User/deployer (in this case the user is `dokku`). Root level means the user has full permission to do anything on the machine, just google "Unix Root" for more details. Dokku level means they only have access to things that the Dokku user has access to. This includes everything related to the deployment of the application, but not everything related to the machine in general.
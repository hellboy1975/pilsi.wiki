PiLSi will eventually have 2 servers:

* Production - based on the `main` branch
* Staging - based on the `staging` branch

At the moment while the site is in testing, only the Staging server is being used.

The site is currently being hosted on [Fly.io](https://fly.io/) and configured using their [fly-laravel](https://github.com/fly-apps/fly-laravel) tool.  Use the `fly` commands instead of the `fly-laravel` commands for deploying.

## Deployments to new servers

From time to time a new server may be needed, or a database refresh required.  In many cases it may be preferable to restore a site using a sanitised copy of Production or Staging data.

If you need to do it from scratch then I'd expect the following steps would be required:

1. Seed the database with `./artisan migrate:fresh --seed`.  This should provide a set of basica data for your site with a South Australian spin.
1. Create an initial user with `./artisan make:filament-user`.  Feel free to repeat this as many times as you'd like, however once a Super Admin is defined you can do all this from the admin area.
1. Generate the Permissions & Policies for Shield with `./artisan shield:install --fresh`
1. Setup your Super User account with `./artisan shield:super-admin`

To run these commands you'd typically need CLI access on the machine you're doing it on. On Fly.io you can connect via SSH using `fly ssh console -a <name-of-instance>`.

These instructions would be the same if you're setting up a local dev environment. If you're using `sail` like I do replace `./artisan` with `sail artisan`.
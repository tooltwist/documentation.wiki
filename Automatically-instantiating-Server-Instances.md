#### DigitalOcean
If you have an account at [DigitalOcean](http://digitalocean.com) (servers starting at 45/month) you can automatically instantiate a new server in about one minute. In a new project directory, initialize the directory with this command:

        $ tooltwist init deploy --digital-ocean

This will:

- create a new 'droplet' (server), with prerequisite software installed (Nodejs, Java, Ruby, Git, Imagemagick, etc)
- prepare an account for user _tooltwist_.
- Copy you public RSA key to allow password-less login to user tooltwist using SSH.
- Install new, unique credentials for FIP on the remote server and the local machine.
- Update tooltwist.js

While you can immediately deployed to this server, it's generally a good idea to first test the configuration by running a Designer on the current machine:

        $ tooltwist --force-designer

Change the web design project and any other details in _tooltwist.js_ as required, then perform a full deployment:

        $ tooltwist

--
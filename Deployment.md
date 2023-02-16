# Requirements:
***
`Capistrano` is used for simplifying and automate deployment. https://github.com/capistrano/capistrano

This project has been integrated with Jenkins for deployment. A couple of credentials have been embedded to Jenkins `Password Parameter`. They are passed down to Capistrano. Capistrano then picks them up. 
* SSH key, credentials, SSH user, etc.
* Branch that code grabs from.

***
`Capistrano` shares a couple of files between different releases. These files must be presented on .<project>/shared/ directory on targeting server.
* database.yml, database connections
* staging.key, decrypt ssh connection parameters to `staging` server 
* production.key, decrypt ssh connection parameters to `production` server


All deployment commands are stored in a Jenkins job, like `ark_manager_deploy_dc3001_capistrano`. Jenkins starts the deployment with manually providing parameters to `Build with Parameters`.


***
Capistrano regular deployment (ROLLBACK='NO') includes: 
* git checkout code
* install ruby according to .ruby-version 
* install bundler according to Gemfile.
* bundle install
* restart customized system services
* restart nginx.service
Most commands are from Capistrano. We can write our own tasks then Capistrano can run them.


***

Capistrano can also rollback to previous deployment if necessary.  The `rollback` can be started from Jenkins by providing `yes` to `ROLLBACK` parameter. 'Rollback' to any previous release other very last one, providing "yes" to "ROLLBACK" and "release_number" to `ROLLBACK_TO_SPECIFIC_RELEASE`.

If "ROLLBACK" to previous release, provide "yes" (anything other than "NO") to "ROLLBACK". Jenkins run command `cap staging deploy:rollback`, as well as "systemctl restart nginx.service". Don't worry Jenkins job already has the command. 
If "ROLLBACK" to any other previous release, provide "yes" AND "release_number" to "ROLLBACK_TO_SPECIFIC_RELEASE". Then run it.

***
Reference:
* https://trac.bpl.org/Repository/ticket/1643
* https://trac.bpl.org/Repository/ticket/1690

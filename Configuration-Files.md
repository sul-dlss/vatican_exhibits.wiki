Spotlight uses configuration files to for setting custom information both public and secret.

## Application Configuration
[https://github.com/sul-dlss/vatican_exhibits/blob/master/config/settings.yml](https://github.com/sul-dlss/vatican_exhibits/blob/master/config/settings.yml) sets the public configuration settings for the application. You can override this on the server by adding additional settings in `/srv/app/shared/config/settings/production.yml`.

## Robots.txt and other "linked files"
Capistrano deploy can configure "linked files" which can be set in a custom manner on the server.

Example: https://github.com/sul-dlss/vatican_exhibits/blob/master/config/deploy.rb#L9

This means that the robots.txt file can be updated by editing: `/srv/app/shared/public/robots.txt`

## Making changes on the server
We discourage making code changes live on the server. Instead, we recommend the following practice:
 - Checkout a branch of the git repository locally
 - Push that branch to the GitHub remote
 - Deploy that branch with your custom changes

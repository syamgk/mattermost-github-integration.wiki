# How to run mattermost-github-integration

1. create incoming webhooks on mattermost application,
 
2. pass it to the container runtime as environment variables

3. then create Webhooks from the github side points to [mattermost-github host].

##Environment variables
HOOK_URL : url to mattermost webhook

CHANNEL_NAME : channel which should be notified

## on docker:
```
$ docker run -e HOOK_URL=<url> \ 
            -e CHANNEL_NAME=<channel> \
            registry.centos.org/mattermost/mattermost-github-integration
```

## on openshift:           
 
Openshift Deployment config:  https://github.com/syamgk/mattermost-github-integration/blob/deploy-config/mm-github.json
```
$ wget https://raw.githubusercontent.com/syamgk/mattermost-github-integration/deploy-config/mm-github.json
$ oc new-app -p MMURL=<url>,CHANNEL=<channel> -f mm-github.json
$ oc expose service github-mm-integration
```
This project includes a `Jenkinsfile` that requires the following credentials to be set up in Jenkins:

|Credential|Type|Description|
|---|---|---|
|${ENV}.cloudhub.credentials|Username/Password|Credentials for logging into CloudHub, for the deployment. `ENV` Must be defined in Jenkins, too.|
|`${ENV}.cloudhub.client.id`|Secret Text|The Client ID to be used when registering this API with **API Manager**|
|`${ENV}.cloudhub.client.secret`|Secret Text|The Client Secret to be used when registering this API with **API Manager**|
|`${ENV}.daapi.audodisc`|Secret Text|The Autodiscovery ID used when registering this API with **API Manager**|
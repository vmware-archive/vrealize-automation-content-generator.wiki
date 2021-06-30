# Generation Context Options

* Global - options that apply for multiple services of vRealize Automation and vRealize Cloud (Codestream. Cloud Assembly, etc.)
    - Project
    - Cloud Proxy
* Cloud Assembly
    - Default flavor
    - Default project placement policy
    - Default cloud account
* Codestream
    - Default email endpoint
    - Default Gerrit listener
    - Default Jenkins endpoint
    - Default branch
    - Default Agent Endpoint
    - Default Jira Endpoint
* Endpoint - should be used in read-only mode, contains information about the target instance
    - Instance - url to target instance
    - Login instance - url to authentication provider
    - Authentication details - username and password or refresh token used for the generation
* Extensibility
    - Default Action Runtime - default is Python
    - Default subscription timeout - in minutes, default is 10
    - Default subscription priority - default is 10
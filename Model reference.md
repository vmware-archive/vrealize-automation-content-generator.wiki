# Model Reference

This is an extensive list of entities and their properties that you can generate currently.

* Common
    - [Project](???)
* Cloud Assembly
    - Cloud Accounts
        - [vSphere Cloud Account](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/infrastructure/VsphereCloudAccount.java)
    - [Cloud Template](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/design/CloudTemplate.java)
    - [Action](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/extensibility/Action.java)
    - [Subscription](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/extensibility/Subscription.java)
    - [Image Mapping](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/infrastructure/ImageMapping.java)
    - [Flavor Mapping](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/cloudassembly/infrastructure/FlavorMapping.java)
* Codestream
    - Endpoints
        - [Agent](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/AgentEndpoint.java)
        - [Email](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/EmailEndpoint.java)
        - [Jenkins](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/JenkinsEndpoint.java)
        - [Jira](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/JiraEndpoint.java)
    - Pipeline
        - Tasks
            - [Codestream](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/CodestreamTask.java)
            - [Condition](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/ConditionTask.java)
            - [Jenkins](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/JenkinsTask.java)
            - [Parallel](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/ParallelTask.java)
            - [Pipeline](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/PipelineTask.java)
            - [Poll](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/PollTask.java)
            - [Rest](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/RestTask.java)
            - [SSH](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/SshTask.java)
        - Notifications
            - [Email](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/EmailNotification.java)
            - [Jira](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/JiraNotification.java)
            - [Webhook](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/WebhookNotification.java)
    - Triggers
        - [Gerrit](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/GerritTrigger.java)
    - [Variable](https://github.com/vmware-samples/vrealize-automation-content-generator/blob/main/vrealize-automation-content-generator-core/src/main/java/com/vmware/devops/model/codestream/Variable.java)
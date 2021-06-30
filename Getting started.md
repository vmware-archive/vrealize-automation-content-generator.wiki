# Getting Started

## Dictionary

- Target system - VMware Cloud or on-prem vRealize Automation system
- Entity - vRealize Automation object that can be generated and/or reverse generated
- Client - Http client that is used to send and receive data to and from vRA
- Model - Our representation of different entities, as required for generation purposes
- Generation - the act of creating content in the target system
- Reverse generation - the act of creating code representation of existing content in the target system

> As the ready-to-use deliverables are not yet published to the respective repositories, you'll need to compile the code locally before following the steps bellow. See the development section of the wiki for more information.

## Starting a new project

It's recommended that you use a Maven project for content development as we've build our tooling around it, but any other project format should work as well if you're confident you can set that up.

1. [Create your project](Working%20with%20Maven%20projects)
    * (Optionally) Reverse generate any existing content
2. [Write content](Model%20reference)
3. [Package and distribute](Packaging)


## Content files format

Content files are written in Groovy and they look like this:

```groovy
import com.vmware.devops.model.cloudassembly.infrastructure.VsphereCloudAccount

return VsphereCloudAccount.builder()
        .hostname("my-vc-url")
        .username("administrator@vsphere.local")
        .password("password")
        .datacenters(["Datacenter"])
        .build()
```

Each configuration can return no generation entities, a single generation entity or a list of generation entities.

## Generation context

Often you may want to specify some defaults when generating content, like a default project of default Jenkins endpoint. These can be set up in the generation context.

```groovy
import com.vmware.devops.GenerationContext
import com.vmware.devops.model.codestream.Input
import com.vmware.devops.model.codestream.JenkinsTask
import com.vmware.devops.model.codestream.Pipeline
import com.vmware.devops.model.codestream.Stage

GenerationContext context = context
context.globalConfiguration.defaultProject = "my-default-project"

return Pipeline.builder()
        .name("sample-pipeline")
        .stages([
                Stage.builder()
                        .name("Stage-1")
                        // .project("override-default")
                        .tasks([
                                JenkinsTask.builder()
                                        .name("Task-1")
                                        .job("test-job")
                                        .inputs([
                                                new Input("changeA", "Hello")
                                        ])
                                        .build()
                        ])
                        .build()
        ])
        .build()
```

In the above example the `sample-pipeline` Codestream pipeline will be created in the `my-default-project` project. If you want to override the defaults, simply define the project for the pipeline `.project("override-default")`

The generation context is a [singleton](https://en.wikipedia.org/wiki/Singleton_pattern), so changes there persist for every content file that's processed after the one that modifies it. For bigger projects, is recommended that you extract changes in the generation context in a separate files, so they are easy to track.  

Full list of options in the generation context is available [here](Generation%20context%20options). 

## Generation and reverse generation
For more information how generation and reverse generation works under the hood, see [Generation and reverse generation](Generation%20and%20reverse%20generation) 
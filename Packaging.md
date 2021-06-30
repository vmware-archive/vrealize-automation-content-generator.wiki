# Packaging

vRealize Automation Content Generator code can be packaged and distributed in several different ways depending on the use case.

* Plain files / archive - good for small project or when you want to share a single piece of configuration. The consumer can then
    * Import them to another project
    * Use a CLI container to process them (see [CLI Container as execution platform](CLI%20Container%20as%20execution%20platform))
* Docker container - good for sharing a ready-to-use content package. For this you'll need to extend the provided image from [CLI Container as execution platform](CLI%20Container%20as%20execution%20platform) or create one from scratch.
* Project - good for development and maintenance of content as it can be stored under SCM. This can be any project format you like, the recommended format is Maven.

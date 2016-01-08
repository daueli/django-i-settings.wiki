Settings depending on some parameters.. usually machine/hw/sw/environment?

For hardcore production these files should not be actually used. It makes little sense to have a settings file with dependencies on production. This is why I want to introduce a "save/dump" to create a settings file which can be checked for production.

I found this environment useful for development and prototyping. But also with a bit of problems: too much freedom, I was duplicating configurations.
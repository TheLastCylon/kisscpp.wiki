In large corporate environments, one often has to have multiple instances of the same application running. That usually means a massive administration effort and duplication of configuration files for each instance of the application.

KISSCPP solves this through mechanisms that allow you to uniquely identifying not only the application, but also each running instance of the application.

Each kisscpp application has the ability to load a configuration common to all its instances, as well as a configuration specific to any one particular running instance of that application.

It's best to keep the application id the same as that of the name of the binary executable, I don't know of any situation where I'd want the application id to differ from the name of the binary executable, but its quite possible to do so.

Further more, I prefer to use a numerical instance id. But that's my personal preference. If you wish, you can use any arbitrary string to use as an application id.
# The Build System #

Provided with the project is a complicated build system.

    node build [server|bundle] (--production|--development)

### Mode ###

null vs server vs bundle

### Stage Flags ###

There are two stages, one is "development," while the other is "production." When in production, the code is minified and uglified.

If no flag is given, the build will assume ``--development``.
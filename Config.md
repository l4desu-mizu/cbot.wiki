# Configuration

Currently active config keywords for the Bot:
 - ``username`` names the Bot
 - ``password`` access password to a server (might be better in connector...)
 - ``channel`` channel the bot should move to
 - ``certificate`` a certificate file if available
 - ``certificateKey`` a key file for the certificate
 - ``script`` a script value, properties subject to change for each bot (e. g. HttpBot connects to the address in this field, and it is required)
 - ``connector`` a connector object describing the connection (see below)

Currently active config keywords for the connector:
 - ``type`` the type of the connection (currently bound to bot type...)
 - ``server`` the target server address (hostname or ip)
 - ``port`` the port of the service to connect to

For an example refere to the example.cfg within the repository.
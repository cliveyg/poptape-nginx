# poptape-nginx
Example nginx config file for the poptape auction system.
When in production it is expected that all api calls go through the [poptape api server](https://github.com/cliveyg/poptape-apiserver) so we would remove all the other reverse proxy configurations to reduce both the number of http calls from the client and the attack surface of the app.

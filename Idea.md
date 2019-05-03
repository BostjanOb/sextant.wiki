# Trinidad??
Named after Magellan ship - subject to change :)
https://en.wikipedia.org/wiki/Trinidad_(ship)

# Short description
Web app to make an overview of web pages and servers. It provides a simple interface to add a web page and it creates a complete map where they are hosted, makes simple health checks (ping, HTTP requests, ...), makes purge request (to clear varnish).

User should have options to add URLs to sites which will then be checked for correct status code (201, 301, ...).

A server should do a simple ping test to see if it’s up. Add a link to direct SSH to the server (ssh://IP).

It is provided as source code (open source) and also as a docker image.

# Hosted solutions (not trying to compete)

Those services provide more detail and complete monitoring solution. This app provides more of an overview of sites and servers where they are hosted.
* https://ohdear.app/
* https://getmissioncontrol.io/

# Current solution

Currently, there is trello board with cards. Problem is that it’s not auto-updated, it gets quickly outdated and there is no simple health check.

# Ideas

* No username / password login … just social (BitBucket, GitHub, Google) - too complicated for simple docker install (user needs to create OAuth credentials, ...)
* When checking for site status, save response time to show some performance site (store for … 14 days?)
* Get favicon from the site and show it as an icon in a list (add an option to overwrite this)
* Check for composer / npm old packages from composer.lock / package.lock (read repositories from social login and link to website)
* Create one PHP file which shows basic info of server and add the option to check it
    * OS type (linux, windows)
    * Check for disk space
    * CPU info
    * Memory info

# Thoughts

* Checking for site status code should have some timeout. Configurable per site?
* How frequently to check site status? Different for main site and subsites?

# Template ideas

* https://tabler.io/
* https://vuetifyjs.com/en/
* Just elements from https://refactoringui.com/

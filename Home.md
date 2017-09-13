# Debugging

If you see something that doesnt look like intended, feel free to create a issue.
To provide good informations please attach the output of "sudo journalctl -b -u sp-daemon"

It should look like that:

    Apr 24 10:34:37 bu5hm4n-laptop sp-daemon[334]: INF<greeter.c:123>Greeter(345) started.
    Apr 24 10:34:37 bu5hm4n-laptop sp-daemon[334]: INF<server.c:163>Greeter said ehllo, wrote system_data
    Apr 24 10:34:37 bu5hm4n-laptop sp-daemon[334]: INF<sessionmgt_logind.c:103>Error, The given field is not specified for
    Apr 24 10:34:46 bu5hm4n-laptop sp-daemon[334]: INF<server.c:192>Greeter login try
    Apr 24 10:34:46 bu5hm4n-laptop sp-daemon[334]: INF<sessionmgt_logind.c:103>Error, The given field is not specified for
    Apr 24 10:34:46 bu5hm4n-laptop sp-daemon[334]: INF<spawnservice.c:105>0x2249960: Activating session c2
    Apr 24 10:34:47 bu5hm4n-laptop sp-daemon[334]: INF<spawnservice.c:110>0x2249960: Session is up
    Apr 24 10:34:47 bu5hm4n-laptop sp-daemon[334]: INF<server.c:101>User Session alive.
    Apr 24 10:34:47 bu5hm4n-laptop sp-daemon[334]: INF<spawnregistery.c:84>Looks like 345 has terminated


# Known problems

## Pam service files are invalid

The pam files of spawny are written with the assertion that there is a other pam file called system-login. This file will be included. If this file does not exist on your system you need to adjust this file name in [spawny](https://github.com/marcelhollerbach/spawny/blob/master/data/spawny)

## /etc/pam.d/spawny include on Fedora
Edit /etc/pam.d/spawny and replace all instance of system-login with password-auth to make spawny work with Fedora.
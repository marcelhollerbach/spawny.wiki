# Deployment

You can install spawny in various ways, one way is to directly download build and install it. The other way is to use it as subproject in your own meson project.

## Troubleshooting

### PAM

There are a few issues with pam, spawnys pam files are importing the standard settings of your distribution, problem here is that most distributions are having different names for theire standard files.
To fix this you can replace system-login in [spawny](https://github.com/marcelhollerbach/spawny/blob/master/data/spawny) with the file that is correct for your distribution.

Fedora: password-auth
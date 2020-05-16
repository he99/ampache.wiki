# Windows installation on IIS7.5

This page shows the steps needed to install Ampache on IIS7.5 (Server 2008R2) in a subdirectoy of "Default Website". 

**WARNING**: This is my first installation of Ampache, most stuff I wanted is working - but likely not everything. 

### What works:

- Web interface and web music player
- The Subsonic API, i.e. mobile applications using this interface

### What did/does not work (so far):

- Streaming Radio stations only seem to work with mp3 streams (m3u playlists don't work)
- Initial catalog creation did not work and had to be fixed manually (accessing the database)
- Catalog scanning seemed not to work, so I used the command line utilities (maybe I simply did not long enough)

## Prerequisites

- IIS7.5 installed (IIS was already installed/running on my 2008R2 server)
- Git, composer etc. installed (only required if you want to clone and build Ampache as described in the manual at https://github.com/ampache/ampache/wiki/Installation)
- MySQL or MariaDB installed (I've used MariaDB 10.4 x64)

## Installation steps

Main steps are:
- Install IIS and required addons 
- Clone/install and configure Ampache
- Configure IIS folder security 
- Configure IIS rewriting
- Configure scheduled tasks

### Install IIS modules

I've used WebPI to install the following modules

- PHP 7.4.1 
- URL Rewrite V2.1

As I had already installed another PHP version on the server, I've also installed PHPManager V2.4 from https://github.com/phpmanager/phpmanager. At the first run it showed a few suggestions - I followed them all.

[[images/PHPManager.png]]



### Install URL Rewrite
Running on IIS requires the URL Rewrite addon (similar to mod_rewrite on Apache). I've used WebPI to install the module - searching for "Rewrite" listed "URL Rewrite V2.1" which I then installed.



https://docs.microsoft.com/en-us/iis/extensions/url-rewrite-module/using-failed-request-tracing-to-trace-rewrite-rules

[[images/IIS Test pattern.png]]


# Windows installation on IIS7.5

This page shows the steps needed to install Ampache on IIS7.5 (Server 2008R2) in a subdirectoy of "Default Website". 

**WARNING**: This is my first installation of Ampache, most stuff I wanted is working - but likely not everything. 

### What works:
- Web interface and web music player
- The Subsonic API, i.e. mobile applications using this interface

### What did/does not work (so far):
- Streaming Radio stations only seem to work if there is a mp3 stream (m3u playlists don't work)
- Initial catalog creation did not work and had to be fixed manually (accessing the database)
- Catalog scanning seemed not to work, so I used the command line utilities (maybe I simply did not long enough)

## Prerequisites
- IIS7.5 installed (IIS was already installed/running on my 2008R2 server)
- Git, composer etc. installed (only required if you want to clone and build Ampache as described in the manual at https://github.com/ampache/ampache/wiki/Installation)

## Installation steps
Main steps are:
- Install IIS and required addons 
- Install MariaDB
- Configure IIS folder security and clone/install Ampache
- Configure IIS rewriting
- Configure scheduled tasks

### Install 

[[images/IIS Test pattern.png]]


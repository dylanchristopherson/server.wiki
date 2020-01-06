# Plex

Download the installer from the link below:

    https://www.plex.tv/media-server-downloads/

Use a file transfer protocol to get the download to the server. Then install using:
 
    sudo yum install plexmediaserver...filename...rpm

The plex server should supposedly be running

    https://127.0.0.1:32400

If Plex isn't popping up, make sure to let access through the firewall. 

    Port: 32400/tcp

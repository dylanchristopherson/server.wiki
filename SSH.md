## SSH

Use the following file for SSH configuration

    cd /etc/ssh/
    less sshd_config
    sudo systemctl sshd restart


Creating new users and adding keys `ssh-copy-id`

## SSH-Keys

SSH Keys:

https://serverpilot.io/docs/how-to-use-ssh-public-key-authentication/

```

1.    Generate a key pair.
2.    Give someone (or a server) the public key.
3.    Later, anytime you want to authenticate, the person (or the server) asks you to prove you have the private key that corresponds to the public key.
4.    You prove you have the private key.

```


To disable password authentication, head to
`sudo vim /etc/ssh/sshd_config`
and edit the lines `PasswordAuthentication` and `ChallengeResponseAuthentication`. Set them too

```
PasswordAuthentication no
ChallengeResponseAuthentication no
```

Make sure to either reboot or restart the server

## SSH Config

`vim ~/.ssh/config`

Default template for ssh config
```
Host <hostname>
        HostName <hostname>   ex: 127.0.0.1
        User <user>           ex: dylan
```
Use the DNS name
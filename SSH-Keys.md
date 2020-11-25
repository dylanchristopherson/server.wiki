To disable password authentication, head to
`sudo vim /etc/ssh/sshd_config`
and edit the lines `PasswordAuthentication` and `ChallengeResponseAuthentication`. Set them too

```
PasswordAuthentication no
ChallengeResponseAuthentication no
```

Make sure to either reboot or restart the server
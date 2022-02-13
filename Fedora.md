Update: `sudo dnf upgrade`

See free space on mounted disks: `sudo df -h`

### Release cycle

Fedora releases two major OS versions every year! Make sure to stay updated

[EOL releases](https://docs.fedoraproject.org/en-US/releases/eol/)

[Upgrading to a new release of fedora](https://docs.fedoraproject.org/en-US/quick-docs/upgrading/)

### Keep a task running in the background

https://askubuntu.com/questions/8653/how-to-keep-processes-running-after-ending-ssh-session

### Taking a system backup

https://fedoramagazine.org/taking-smart-backups-duplicity/

May need to look into this more...

### tmux

`sudo dnf -y install tmux`

### Troubleshooting

[/dev/mapper-fedora-root is full](https://gist.github.com/181192/cf7eb42a25538ccdb8d0bb7dd57cf236)
<br>[Other link that's necessary](https://unix.stackexchange.com/a/389552)
```

[dylan@sigma ~]$ sudo df -h
Filesystem               Size  Used Avail Use% Mounted on
devtmpfs                  16G     0   16G   0% /dev
tmpfs                     16G  592K   16G   1% /dev/shm
tmpfs                     16G   50M   16G   1% /run
tmpfs                     16G     0   16G   0% /sys/fs/cgroup
/dev/mapper/fedora-root   15G   15G   20K 100% /
tmpfs                     16G   24K   16G   1% /tmp
/dev/loop0                56M   56M     0 100% /var/lib/snapd/snap/core18/2074
/dev/loop2                11M   11M     0 100% /var/lib/snapd/snap/kubectl/1931
/dev/loop3               100M  100M     0 100% /var/lib/snapd/snap/core/10958
/dev/loop5               9.2M  9.2M     0 100% /var/lib/snapd/snap/kubectl/1861
/dev/loop1                62M   62M     0 100% /var/lib/snapd/snap/core20/975
/dev/loop6                50M   50M     0 100% /var/lib/snapd/snap/certbot/1042
/dev/loop4                56M   56M     0 100% /var/lib/snapd/snap/core18/1997
/dev/loop7                51M   51M     0 100% /var/lib/snapd/snap/certbot/1093
/dev/loop9               100M  100M     0 100% /var/lib/snapd/snap/core/10908
/dev/loop8                62M   62M     0 100% /var/lib/snapd/snap/core20/904
/dev/sda1               1014M  281M  734M  28% /boot

```
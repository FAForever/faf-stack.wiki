* Join the faforever system user tmux: `sudo -u faforever tmux a`
* Clean ZFS cache (until replay caching is solved): `sudo echo 3 > /proc/sys/vm/drop_caches`
The list below mentions all server-specific changes we manually performed

* Swappines reduced from 60 to 1 (more details how to do it [here](https://docs.couchbase.com/server/4.0/install/install-swap-space.html))
* net.core.netdev_budget increased from 300 to 3000
* net.core.netdev_budget_usecs increased from 2000 to 4000
Lustre healthchecks for Pacemaker
---------------------------------

These files are from the lustre-resource-agents contrib section from lustre. However, this code hasn't been maintained in a decade, and the health checker system is now different.

This is my work on bringing this work up to date so modern pacemaker deployments can use them.

TODO: Build a custom RA to monitor Lustre deployments that is based on the ocf:Filesystem one, except also watches for readonly via monitor actions.
# Remove need of trap_exit
A client, like eredis_cluster, uses `process_flag(trap_exit, true)` when starting a eredis client using:
`eredis:start_link(Address, Port, Options)`
We should make sure we dont crash and return an error instead (only applicable with `no_reconnect`)



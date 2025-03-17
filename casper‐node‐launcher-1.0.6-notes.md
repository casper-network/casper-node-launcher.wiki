# New node_util functionality.  

I just published casper-node-launcher 1.0.6 for documentation updates and mostly node_util.py.  Updating to this will restart your node.  
You can pull down the new node_util.py (without restarting you node) from github with:

```bash
cd /etc/casper
sudo -u casper curl -JLO https://raw.githubusercontent.com/casper-network/casper-node-launcher/refs/heads/main/resources/maintainer_scripts/node_util.py
sudo chmod +x /etc/casper/node_util.py
```

New subcommands:
```
  node_error_log - Get nodes current teardown error log. Same as 'cat /var/log/casper-node.stderr.log`
  node_log - Get nodes current logs. Same as 'cat /var/log/casper-node.log` with grep added if using arguments
        and tail if following.
  node_status - Get full status of node
  sidecar_log - Get log from casper-sidecar. Same as `journalctl -u casper-sidecar --no-pager`
  sidecar_restart - Restart casper-sidecar. Use 'sudo'.
  sidecar_start - Start casper-sidecar. Use 'sudo'.
        Same as `sudo systemctl start casper-sidecar`
  sidecar_status - Get systemd status of casper-sidecar. Same as `systemctl status casper-sidecar`
  sidecar_stop - Stop casper-sidecar. Use 'sudo'.
        Same as `sudo systemctl stop casper-sidecar`
```

Most of the sidecar commands are simply one liners in terminal, but collecting them here keeps you from having to remember them.

Also added is `node_log` with flags to show only errors or warnings. This should be helpful for those not used to grepping commands for this.
# Zabbix Vision for Splunk 1.1.3

22 November 2026 · Stable release · Apache-2.0

Corrects Linux file permissions in the install archive for Splunk AppInspect's `check_for_bin_files` check. The example UserParameter wrapper and other interpreter-run files are packaged as `0644`. The modular input remains executable. CI now checks the permissions in the generated archive.

Zabbix Vision for Splunk is available on [Splunkbase](https://splunkbase.splunk.com/app/10503). Use the [installation guide](INSTALLATION.md) for a new installation or upgrade of `zabbix_vision`. The setup fix from 1.1.2 is included.

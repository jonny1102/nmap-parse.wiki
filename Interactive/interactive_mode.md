# Interactive Mode
The interactive mode loads all nmap XML files into memory and allows them to be filtered via an interactive prompt.

_Note: All examples below use the example XML file located at: https://raw.githubusercontent.com/nmap/nmap/master/zenmap/radialnet/share/sample/nmap_example.xml_

![Interactive Banner](https://user-images.githubusercontent.com/4865100/53416440-6eb4d580-39cb-11e9-8508-6201eacaac42.png)

## Main command (list) - Default Output

![list Default Output](https://user-images.githubusercontent.com/4865100/53419387-b3dc0600-39d1-11e9-859c-880b0ddfcc0f.png)

## Filters
Filters and be displayed using the `show options` command, which will output the current filters. Below shows the output of this command with the default values. Filters are configured via the `set` command, e.g. `set service_filter http,https`

![Show Options Command](https://user-images.githubusercontent.com/4865100/53417347-50e87000-39cd-11e9-985d-fdaa089f07e9.png)

### service_filter
The service filter accepts a comma separated list of services (e.g. http,telnet) and will cause other commands to only show hosts which have one or more of the configured services. Tab completion support when possible. As shown in the below screenshot, all matched hosts are listed (with all open ports), however only the ports running matched services are highlighted.

![service_filter](https://user-images.githubusercontent.com/4865100/53417719-13d0ad80-39ce-11e9-8b08-67f54c11f878.png)

### port_filter
The port_filter accepts a comma separated list of ports (e.g. 21,80,161) and will cause other commands to only show hosts which have one or more of the specified ports open. As shown in the below screenshot, all matched hosts are listed (with all open ports), however only the ports that matched the port filter are highlighted.

![port_filter](https://user-images.githubusercontent.com/4865100/53418034-cb65bf80-39ce-11e9-82d8-4a743e118672.png)

### host_filter
The host_filter accepts a comma separated list of IP's, CIDR ranges and/or files and will cause other commands to only show hosts which are within the filter. Tab completion is supported for imported IP's. When a file is specified, the hosts should be listed one per line. As shown in the below screenshot, all matched hosts are listed from all three sources (IP, CIDR and filename). The contents of /tmp/targets.txt are `66.35.250.203`

![host_filter](https://user-images.githubusercontent.com/4865100/53418204-27304880-39cf-11e9-93b6-2be11c8c5beb.png)

### only_alive and have_ports
The only_alive option will prevent any hosts with an nmap status of "down" from being listed
The have_ports option will prevent any hosts without open ports from being listed

## Additional Options
### Verbose
`set verbose True` will cause more verbose output for many of the other commands
### Raw
`set raw True` will prevent headings from being displayed in console output. 

_Note: Headings and other status messages are only output to console, they will not be included when output is piped to other commands or redirected to files or clipboard_
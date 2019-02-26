# `ports` Command
The `ports` command will list all unique TCP and UDP ports open on hosts that match the filter. You can also optionally specify the protocol to display, options are:
* TCP
* UDP
* Combined
* Default

![ports](https://user-images.githubusercontent.com/4865100/53420365-927c1980-39d3-11e9-9eba-cef817061f66.png)

## Usage
The ports command can be run with no parameters, which will cause TCP, UDP and a combined list of ports to be displayed. If a protocol is specified, only ports for that protocol will be listed.
`ports [protocol]'
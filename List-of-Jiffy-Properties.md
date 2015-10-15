# Jiffy Properties

The following is a list of the properties for a Jiffy server with a description for each

- [`jiffy.port`](#jiffy.port)
- [`jiffy.port.min`](#jiffy.port.min)
- [`jiffy.port.max`](#jiffy.port.max)
- [`jiffy.protocol`](#jiffy.protocol)



### jiffy.port

`jiffy.port` is the port that the server will look for connections on.

### jiffy.port.min

`jiffy.port.min` is the smallest port number that a jiffy server port is allowed to listen on

### jiffy.port.max

`jiffy.port.max` is the maximum port that jiffy is allowed to run on.

### jiffy.protocol

`jiffy.protocol` is the protocol that your jiffy server is allowed to run on. For this property the allowed values are either `http` or `https`. If `https` is specified, then the server will create a keystore and certificate for secure communications.
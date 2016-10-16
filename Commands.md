Porno-king is fully port knocking utility, so a lot of commands and functionalities are embedded on.

## scan
The scan command help you to discover hidden sequence on server side.

Each combination of ports are tested while the right sequence does not appear.

When the right sequence is found porno-king print her on the standard output.

### Synopsis
```shell
$ porn scan <host> <port[:proto]> [port[:proto]] ...
```

### Arguments
#### Ports 
The ports sequence to test on server

Each ports can be tested with specific protocol.

Allowed protocols are:
- TCP
- UDP

So you can specify used protocol like this:
```shell
porn scan 7000:tcp 8000:udp 9000:tcp 127.0.0.1
```

If protocol are not specified TCP is used by default.
#### Host
The host to test

Host can be an IPv4 address or a domain name.

### Options
#### -t / --timeout
User timeout define

Timeout option must be an floating value
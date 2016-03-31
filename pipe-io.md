# struct uv_pipe_t

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/uv_pipe_t.jpg)

Notes: uv_pipe_t is a subclass of [uv_handle_t](https://github.com/paulran/libuv-source-analysis/wiki/tcp-io#struct-uv_handle_t).

## pipe socket and sockaddr
```c
int sockfd = uv__socket(AF_UNIX, SOCK_STREAM, 0);

const char* pipe_fname = "/tmp/uv-test-sock";
struct sockaddr_un saddr;
memset(&saddr, 0, sizeof(saddr));
saddr.sun_family = AF_UNIX;
strncpy(saddr.sun_path, pipe_fname, sizeof(saddr.sun_path) - 1);
saddr.sun_path[sizeof(saddr.sun_path) - 1] = '\0';
```

## tcp socket and sockaddr
```c
int sockfd = uv__socket(AF_INET, SOCK_STREAM, 0);

const char* ip = "0.0.0.0";
int port = 9123;
struct sockaddr_in addr;
memset(&addr, 0, sizeof(addr));
addr.sin_family = AF_INET;
addr.sin_port = htons(port);
addr.sin_addr.s_addr = inet_addr(ip);
```

---------------------------------------
# pipe() and socketpair()

1. [pipe()](http://man7.org/linux/man-pages/man2/pipe.2.html): creates a pipe, a unidirectional data channel that can be used for interprocess communication.
2. [socketpair()](http://man7.org/linux/man-pages/man2/socketpair.2.html): create a pair of connected sockets.

---------------------------------------
# [AF_UNIX](http://man7.org/linux/man-pages/man7/unix.7.html)

NAME

       unix - sockets for local interprocess communication
SYNOPSIS

       #include <sys/socket.h>
       #include <sys/un.h>

       unix_socket = socket(AF_UNIX, type, 0);
       error = socketpair(AF_UNIX, type, 0, int *sv);
DESCRIPTION         top

       The AF_UNIX (also known as AF_LOCAL) socket family is used to
       communicate between processes on the same machine efficiently.
       Traditionally, UNIX domain sockets can be either unnamed, or bound to
       a filesystem pathname (marked as being of type socket).  Linux also
       supports an abstract namespace which is independent of the
       filesystem.

       Valid socket types in the UNIX domain are: SOCK_STREAM, for a stream-
       oriented socket; SOCK_DGRAM, for a datagram-oriented socket that
       preserves message boundaries (as on most UNIX implementations, UNIX
       domain datagram sockets are always reliable and don't reorder
       datagrams); and (since Linux 2.6.4) SOCK_SEQPACKET, for a sequenced-
       packet socket that is connection-oriented, preserves message
       boundaries, and delivers messages in the order that they were sent.

       UNIX domain sockets support passing file descriptors or process
       credentials to other processes using ancillary data.

   Address format
       A UNIX domain socket address is represented in the following
       structure:

           struct sockaddr_un {
               sa_family_t sun_family;               /* AF_UNIX */
               char        sun_path[108];            /* pathname */
           };

       The sun_family field always contains AF_UNIX.  On Linux sun_path is
       108 bytes in size.
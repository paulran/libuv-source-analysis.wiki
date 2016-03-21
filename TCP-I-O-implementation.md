# TCP I/O samples:

1. echo-server: https://github.com/libuv/libuv/blob/v1.x/test/echo-server.c
2. test-tcp-write-queue-order.c: https://github.com/libuv/libuv/blob/v1.x/test/test-tcp-write-queue-order.c



# Use Flow:

* Raw tcp api:

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/tcp_commu_flow.jpg)

* libuv tcp api:

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/libuv_tcp_commu_flow.jpg)


# Internal implementation:

## class uv_handle_t

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/class_uv_handle.jpg)

 Notes: 

* uv_tcp_t represents a TCP stream or TCP server.

## class uv_tcp_t

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/uv_tcp_t.jpg)

 Notes:

## class uv_loop_t

![](https://github.com/paulran/libuv-source-analysis/blob/master/jpg/uv_loop_t.jpg)
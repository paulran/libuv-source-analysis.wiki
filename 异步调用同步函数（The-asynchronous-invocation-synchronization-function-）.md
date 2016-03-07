* 基础结构
`struct uv_loop_s {
......
  void* wq[2];
  uv_mutex_t wq_mutex;
  uv_async_t wq_async;
......
  struct uv__async async_watcher;
};`

  libuv 通过多线程的方式来实现异步调用同步函数。
  异步实现 getaddrinfo、getnameinfo，获取到结果后，通过线程间发送消息通知网络线程。
  uv_getaddrinfo -> uv__work_submit(loop,
                    &req->work_req,
                    uv__getaddrinfo_work,
                    uv__getaddrinfo_done);  -> thread::worker -> uv__getaddrinfo_work -> getaddrinfo -> uv_async_send
                 -> uv__async_io -> typedef void (*uv_getaddrinfo_cb)(uv_getaddrinfo_t* req,
                                    int status,
                                    struct addrinfo* res);

  uv_getnameinfo -> uv__work_submit(loop,
                    &req->work_req,
                    uv__getnameinfo_work,
                    uv__getnameinfo_done); -> thread::worker -> uv__getnameinfo_work -> getnameinfo

  应用层调用 uv_getaddrinfo、uv_getnameinfo，函数内部会产生一个 work request，这个 request 会被放入到线程间的共享队列里。 


uv_getaddrinfo_t is a subclass of uv_req_t.
typedef struct uv_getaddrinfo_s uv_getaddrinfo_t;
uv_getaddrinfo_s is a request object for uv_getaddrinfo.

* 参考：
1. offsetof(s,m)
offsetof 求某个结构体的特定成员在结构体里面的偏移量。
(s *)0 是骗编译器说有一个指向类（或结构）s的指针，其值为0。
&((s *)0)->m 是要取得类s中成员变量m的地址。
由于这个类（或结构）的基址为0，这时m的地址当然就是m在s中的偏移了。
(s *)0 是把0地址转换为s指针类型，然后从这个指针上“取”m成员再取址，而m成员的地址转换后结果就是m成员相对于整个对象的偏移量（我们既然是从0地址开始算的，就不用再减去起始地址0）。

#define QUEUE_DATA(ptr, type, field)                                          \
  ((type *) ((char *) (ptr) - offsetof(type, field)))
是因为在 field 域存储了这个 type 类型的变量的地址。

struct uv__work* w;
QUEUE* q;
w = QUEUE_DATA(q, struct uv__work, wq);
在 q 偏移 offsetof(struct uv__work, wq) 的位置存储了 struct uv__work 这个类型的某个变量的地址。


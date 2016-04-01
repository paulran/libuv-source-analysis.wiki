
# struct uv_fs_event_t
```c
struct uv_fs_event_s {
  /* public */
  void* data;
  /* read-only */
  uv_loop_t* loop;
  uv_handle_type type;
  /* private */
  uv_close_cb close_cb;
  void* handle_queue[2];
  union {
    int fd;
    void* reserved[4];
  } u;

  uv_handle_t* next_closing;
  unsigned int flags;

  /* private */
  char* path;

  uv_fs_event_cb cb;

  void* watchers[2];
  int wd;
};
```

# struct uv_loop_t associated with fs_event
```c
struct uv_loop_s {
  ... ...
  uv__io_t inotify_read_watcher;
  void* inotify_watchers;
  int inotify_fd;
};
```


***
# [inotify](http://linux.die.net/man/7/inotify)

Name

inotify - monitoring file system events

Description

The inotify API provides a mechanism for monitoring file system events. Inotify can be used to monitor individual files, or to monitor directories. When a directory is monitored, inotify will return events for the directory itself, and for files inside the directory.

The following system calls are used with this API: inotify_init(2) (or inotify_init1(2)), inotify_add_watch(2), inotify_rm_watch(2), read(2), and close(2).

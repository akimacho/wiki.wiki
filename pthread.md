# POSIXスレッド

## pthread_create()

```c
int pthread_create(
    pthread_t *thread,
    const pthread_attr_t *attr,
    void *(*start_routine) (void *),
    void *arg
);
```

## pthread_join()

```c
int pthread_join(
    pthread_t thread,
    void **retval
);
```

## pthread_mutex_lock()

```c
int pthread_mutex_lock(pthread_mutex_t *mutex);
```

## pthread_mutex_unlock()

```c
int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

## 参考

* [共通のスレッド: POSIX スレッドの説明](https://www.ibm.com/developerworks/jp/linux/library/l-posix1/)
* [POSIX Threads Programming](https://computing.llnl.gov/tutorials/pthreads/)
* [Man page of PTHREADS](http://linuxjm.osdn.jp/html/LDP_man-pages/man7/pthreads.7.html)

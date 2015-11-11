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



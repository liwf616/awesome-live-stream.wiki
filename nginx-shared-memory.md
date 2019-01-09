# Nginx 共享内存


## 1、结构体

- **ngx\_shm\_zone_s结构（ngx\_cycle.h）**

> nginx共享内存结构体使用共享内存锁保证安全

```
struct ngx_shm_zone_s {
    /* 通常指向创建该共享内存模块的上下文结构体，
       如对于 ngx_http_limit_req_module 模块，则指向
       ngx_http_limit_req_ctx_t 结构体 
    */
    void                     *data;
    
    /* 描述一块共享内存 */
    ngx_shm_t                 shm;

    /* 创建成功后回调初始化共享内存
    typedef ngx_int_t (*ngx_shm_zone_init_pt) (ngx_shm_zone_t *zone, void *data);
    data不空表示复用旧数据 */
    
    ngx_shm_zone_init_pt      init;

    /* 关联的标记，防止同名通常是创建共享内存的模块指针 */
    void                     *tag;

    void                     *sync;

    /* reload时是否复用 */
    ngx_uint_t                noreuse;  /* unsigned  noreuse:1; */
};
```

- **ngx\_shm\_t结构（ngx_shmem.h）**

```
typedef struct {
    /* 执行共享内存的起始地址 */
    u_char      *addr;
    /* 共享内存的长度 */
    size_t       size;
    /* 共享内存的名称 */
    ngx_str_t    name;
    /* 记录日志的 ngx_log_t 对象 */
    ngx_log_t   *log;
    /* 表示共享内存是否已经分配过的标志位，为 1 时表示已经存在 */
    ngx_uint_t   exists; /* unsigned exists:1 */
}ngx_shm_t;
```
# Понятие VFS

Роль VFS.

Пример `cp f1 f2` на разных ф.с.

**VFS - это абстрактный слой между процессами (программами) и реализациями файловых систем.**

## Классы ф.с.
Три класса ф.с.:
* дисковые (+ виртуальные блочные устройства `/dev/loop`)
* сетевые (NFS, Samba, (GFS, Ceph кластерные отдельно?), ...)
* виртуальные (proc, sysfs, ...)

Регистрация ф.с. Корневая ф.с. Монтирование ф.с.

# Общая модель
Объектно-ориентированный подход. Объект хранится в соответствующей структуре данных, которая включает в себя атрибуты объекта и указатель на таблицу методов объекта (указателей на функции).

## Четыре типа объектов

### суперблок

[struct super_block](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1236)

[extern struct list_head super_blocks](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1208)

[struct super_operations](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1592)

### индексный дескриптор

[struct inode](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L521)

[struct inode_operations](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1548)

### файл (не имеет образа на диске)

[struct file](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L763)

    loff_t                  f_pos
    atomic_long_t           f_count
    const struct file_operations    *f_op

Файловые операции

[struct file_operations](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1517)

### элемент каталога (не имеет образа на диске)

[struct dentry](http://lxr.free-electrons.com/source/include/linux/dcache.h?v=3.10#L103)

[struct dentry_operations](http://lxr.free-electrons.com/source/include/linux/dcache.h?v=3.10#L146)

Пример с тремя процессами и одним файлом.

## Системные вызовы к VFS

# Связь с процессом

[struct fs_struct](http://lxr.free-electrons.com/source/include/linux/fs_struct.h?v=3.10#L8)

    struct fs_struct *my_fs_struct = задача->fs;
    my_fs_struct->root.dentry->d_name.name
    my_fs_struct->pwd.dentry->d_name.name

## Таблица открытых файлов процесса

[struct files_struct](http://lxr.free-electrons.com/source/include/linux/fdtable.h?v=3.10#L45)

[struct fdtable](http://lxr.free-electrons.com/source/include/linux/fdtable.h?v=3.10#L24)

[struct path](http://lxr.free-electrons.com/source/include/linux/path.h?v=3.10#L7)

    struct fdtable *my_fdtable;
    my_fdtable = files_fdtable(задача->files);
    my_fdtable->fd[i]->f_path;

# Регистрация типа ф.с.

Каждая зарегистрированная ф.с. представлена в виде объекта [struct file_system_type](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1804)

`const char *name;` // имя ф.с.

`struct file_system_type * next;` // однонаправленный список всех известных ядру типов ф.с.

`extern int register_filesystem(struct file_system_type *);` - регистрация ф.с.

# Монтирование ф.с.

[struct vfsmount](http://lxr.free-electrons.com/source/include/linux/mount.h?v=3.10#L52)

Примеры флагов монтирования:

    #define MNT_NOSUID      0x01
    #define MNT_NODEV       0x02
    #define MNT_NOEXEC      0x04
    #define MNT_NOATIME     0x08
    #define MNT_READONLY    0x40

# Вспомогательные структуры данных

[struct qstr](http://lxr.free-electrons.com/source/include/linux/dcache.h?v=3.10#L42)

[struct list_head](http://lxr.free-electrons.com/source/include/linux/types.h?v=3.10#L185)

[struct task_struct](http://lxr.free-electrons.com/source/include/linux/sched.h?v=3.10#L1033)

[for_each_process](http://lxr.free-electrons.com/source/include/linux/sched.h?v=3.10#L2151)

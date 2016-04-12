# Назначение procfs

Доступ к структурам данных ядра.

# Объект procfs

[struct proc_dir_entry](http://lxr.free-electrons.com/source/fs/proc/internal.h?v=3.10#L32)

    umode_t mode;
    kuid_t uid;
    kgid_t gid;
    const struct file_operations *proc_fops;
    char name[];

# Создание узла в procfs

[static inline struct proc_dir_entry *proc_create](http://lxr.free-electrons.com/source/include/linux/proc_fs.h?v=3.10#L30)

# Лабораторная работа

[[Лабораторная работа "Файловая система procfs"]]

# Дополнительная информация

1. Глава из книги ["The Linux Kernel Module Programming Guide"](http://linux.die.net/lkmpg/) [Manage /proc file with standard filesystem](http://linux.die.net/lkmpg/x810.html)

1. [Access the Linux kernel using the /proc filesystem](http://www.ibm.com/developerworks/linux/library/l-proc/index.html)

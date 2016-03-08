# Понятие VFS

Роль VFS.

Пример `cp f1 f2` на разных ф.с.

VFS - это абстрактный слой между процессами (программами) и реализациями файловых систем.

## Классы (типы) ф.с.
Три класса ф.с.:
* дисковые (+ виртуальные блочные устройства `/dev/loop`)
* сетевые
* виртуальные (`/proc`, ...)
Монтирование.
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

[struct file_operations](http://lxr.free-electrons.com/source/include/linux/fs.h?v=3.10#L1517)
### элемент каталога
[struct dentry](http://lxr.free-electrons.com/source/include/linux/dcache.h?v=3.10#L103)

[struct dentry_operations](http://lxr.free-electrons.com/source/include/linux/dcache.h?v=3.10#L146)

Пример с тремя процессами и одним файлом.

## Системные вызовы к VFS

# Вспомогательные структуры данных
[struct list_head](http://lxr.free-electrons.com/source/include/linux/types.h?v=3.10#L185)


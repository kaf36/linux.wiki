# Понятие VFS
Роль VFS, пример cp.
VFS - это абстрактный слой между процессами (программами) и реализациями файловых систем.
## Три класса ф.с.
дисковые
сетевые
виртуальные (+ виртуальные блочные устройства /dev/loop)
Монтирование.
# Общая модель
Объектно-ориентированный подход. Объект хранится в соответствующей структуре данных, которая включает в себя атрибуты объекта и указатель на таблицу методов объекта (указателей на функции).
## Четыре типа объектов:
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
Пример с тремя процессами и одним файлом.
Системные вызовы к VFS



[struct list_head](http://lxr.free-electrons.com/source/include/linux/types.h?v=3.10#L185)


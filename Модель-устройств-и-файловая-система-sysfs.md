# Модель устройств

## Объект ядра kobject

[struct kobject](http://lxr.free-electrons.com/source/include/linux/kobject.h?v=3.10#L60)

### Встраивается в другие объекты. [Пример:](http://lxr.free-electrons.com/source/include/linux/cdev.h?v=3.10#L12)

    struct cdev {
        **struct kobject kobj;**
        struct module *owner;
        const struct file_operations *ops;
        struct list_head list;
        dev_t dev;
        unsigned int count;
    };


## struct kobj_type

[struct kobj_type](http://lxr.free-electrons.com/source/include/linux/kobject.h?v=3.10#L108)

## [struct kset](http://lxr.free-electrons.com/source/include/linux/kobject.h?v=3.10#L159)

    /* The global /sys/kernel/ kobject for people to chain off of */
    extern struct kobject *kernel_kobj;
    /* The global /sys/kernel/mm/ kobject for people to chain off of */
    extern struct kobject *mm_kobj;

## Создание и удаление

    void kobject_init(struct kobject *kobj, struct kobj_type *ktype);
    int kobject_add(struct kobject *kobj, struct kobject *parent, const char *fmt, ...);
    int kobject_init_and_add(struct kobject *kobj,
        struct kobj_type *ktype, struct kobject *parent,
        const char *fmt, ...);
    void kobject_del(struct kobject *kobj);

## Захват и освобождение

    struct kobject *kobject_get(struct kobject *kobj);
    void kobject_put(struct kobject *kobj);

### [Пример](http://lxr.free-electrons.com/source/fs/char_dev.c?v=3.10#L344)

344 static struct kobject *cdev_get(struct cdev *p)
345 {
346         struct module *owner = p->owner;
347         struct kobject *kobj;
348 
349         if (owner && !try_module_get(owner))
350                 return NULL;
351         kobj = kobject_get(&p->kobj);
352         if (!kobj)
353                 module_put(owner);
354         return kobj;
355 }
356 
357 void cdev_put(struct cdev *p)
358 {
359         if (p) {
360                 struct module *owner = p->owner;
361                 kobject_put(&p->kobj);
362                 module_put(owner);
363         }
364 }


# Файловая система sysfs

## 

# Пример реализации

[Sample kobject implementation](http://lxr.free-electrons.com/source/samples/kobject/kobject-example.c)

# Ссылки
[Презентация kobject, ksets, and ktypes](https://lwn.net/talks/fosdem-kobject/mgp00001.html)
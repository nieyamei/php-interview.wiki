1. 简述myisam和innodb的区别 
```
  innodb支持事务,外键和行级锁  适合执行大量的INSERT或UPDATE 不保存表的具体行数
  myisam不支持                适合执行大量的SELECT         保存表的具体行数
  InnoDB的设计目标是处理大容量数据库系统 
  我觉得使用InnoDB可以应对更为复杂的情况，特别是对并发的处理要比MyISAM高效。同时结合memcache也可以缓存SELECT来减少SELECT查询，从而提高整体性能
```

2. 简述left join righ join 和inner join的区别
```
  left join(左联接) 返回包括左表中的所有记录和右表中联结字段相等的记录 
  right join(右联接) 返回包括右表中的所有记录和左表中联结字段相等的记录
  inner join(等值连接) 只返回两个表中联结字段相等的行
```

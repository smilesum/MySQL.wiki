## 意义
    连接两张表

## inner join
    得到返回表a和表b同时都存在的数据
```mysql
select * from tableA inner join tableB on tableA.aid = tableB.bid
```
## left join
    返回表a所有的数据和表b与表a匹配的数据
```mysql
select * from tableA left join tableB on tableA.aid = tableB.bid
```
## right join
    返回表a所有的数据和表b与表a匹配的数据
```mysql
select * from tableA right join tableB on tableA.aid = tableB.bid
```
## using
    如果表a和表b需要匹配的字段同名的话就用这个
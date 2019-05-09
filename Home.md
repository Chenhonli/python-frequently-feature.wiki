### 时间
---------
#### dse:
* start_week(today, type='datetime')  
  >返回today的本周第一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为00:00:00。       

  实例：
  >```python
  >time = datetime.datetime.today()
  >start_one = start_week(time)
  >start_two = start_week(time, type='date') 
  >print(start_one) 
  >print(start_two)
  >```

* end_week(today, type='datetime')
  >返回today的本周的最后一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为23:59:59。
 
* start_month(today, type='datetime')
  >返回today的本月的第一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为00:00:00。

  实例：
  >```python
  >start_one = start_month(time)
  >start_two = start_month(time, type='date') 
  >print(start_one) 
  >print(start_two)
  >```

* end_month(today, type='datetime')
  >返回today的本月的最后一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为23:59:59。

* start_quarter(today, type='datetime')
  >返回today的本季度的第一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为00:00:00。

  实例：
  >```python
  >start_one = start_quarter(time)
  >start_two = start_quarter(time, type='date') 
  >print(start_one) 
  >print(start_two)
  >```

* end_quarter(today, type='datetime')
  >返回today的本季度的最后一天，返回类型type默认为datetime，此外还有一种类型date，datetime类型时分秒为23:59:59。

#### timeutil:
* datetime_to_timestamp(dt, tz=None):
  >根据时区tz将datetime类型的dt转换成该时区的timestamp类型

  实例：
  >```python
  >start_one = start_quarter(time)
  >start_two = start_quarter(time, type='date') 
  >print(start_one) 
  >print(start_two)
  >```
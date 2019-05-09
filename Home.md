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
 
  实例：
  >```python
  >start_one = end_week(time)
  >start_two = end_week(time, type='date') 
  >print(start_one) 
  >print(start_two)
  >```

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

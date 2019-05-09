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
* datetime_to_timestamp(dt, tz=None)
  >根据时区tz将datetime类型的UTC时间dt转换成该时区的timestamp类型

  实例：
  >```python
  >utc_time = datetime.datetime.utcnow()
  >local = datetime_to_timestamp(utc_time)
  >print(local)
  >```

* datetime_str_to_timestamp(datetime_str, tz=None)
  >根据时区tz将datetime类型的字符串datetime_str转换成该时区的timestamp(时间戳)

* timestamp_to_datetime(ts, tz=None)
  >根据时区tz将时间戳ts转化成datetime类型

* gen_start_dt(periods, unit='D', type='datetime')
  >生成这样一天,满足该天到当前时间的天数为periods(包含当天)
  >生成这样一天,满足该天是一周中的第一天,该天距离本周周数为period周(包含当周)
  >生成这样一天,满足该天是一月中的第一天,该天距离本月月数为period月(包含当月)

* gen_time_df(periods, unit='D', start=None, type='datetime', complete=False)
  >生成这样时间序列
  >当unit为D时，生成periods天，如果没指定start，则生成从当天计算列出之前的periods天的序列，如果指定start，则生成从start开始的periods天的序列。
  >当unit为W时，生成periods天，如果没指定start，则生成从本周计算列出之前的periods周第一天的序列，如果指定start，则生成从start开始的periods周第一天的序列。
  >当unit为M时，生成periods天，如果没指定start，则生成从本月计算列出之前的periods月第一天的序列，如果指定start，则生成从start开始的periods月第一天的序列。
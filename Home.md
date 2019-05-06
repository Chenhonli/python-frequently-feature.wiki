### 时间
dateutil_start_end<br/>
<br/>
start_week(today, type='datetime')<br/>
&emsp;&emsp;返回today的本周第一天，返回类型type默认为datetime，此外还有一种类型date。<br/>
例：<br/>
```python
time = datetime.datetime.today()
start_one = start_week(time)
start_two = start_week(time, type='date') 
print(start_one) 
print(start_two)
```


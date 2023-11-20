Import required packages:
```python
from influxdb import InfluxDBClient
from datetime import datetime
```

Setup database
```python
client = InfluxDBClient('localhost', 8086, 'test_db')
client.create_database('test_db')
client.switch_database('test_db')
client.get_list_database()
```

Setup payload
```python
json_payload = []
data = {
    # Table name
    "measurement" : "stocks", 
    # Organizing data stuff
    "tags" : { 
        "ticker" : "TSLA"
    },
    # Time stamp
    "time" : datetime.now(), 
    # Data fields
    "fields" : { 
        "open" : 668.37,
        "close" : 667.93
    }
}
json_payload.append(data)
```

Send our payload
```python
client.write_points(json_payload)
```

See results
```python
result = client.query('select * from stocks')
```

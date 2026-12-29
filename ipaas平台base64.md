```python
from java.net import URL
from java.io import ByteArrayOutputStream
from java.util import Base64

url = "http://10.2.1.5:6120/pic?2d48=5489i73-=o291bp82ea*3o9=6180*8l3=6002296739t3=412**ps===112**6b9cc2628-ed2b900-17*le7-od26f5375c13&AccessKeyId=agtt3bN97IeemIUE&Expires=1796270037&Signature=DRc0uyIaJXbosg//krxBlo5YlGY="

conn = URL(url).openConnection()
conn.setConnectTimeout(10000)
conn.setReadTimeout(30000)

stream = conn.getInputStream()
out = ByteArrayOutputStream()

while True:
    b = stream.read()
    if b == -1:
        break
    out.write(b)

stream.close()

data = out.toByteArray()

# Base64 编码
base64_data = Base64.getEncoder().encodeToString(data)

# 返回测试信息
output = {
    "file_size": len(data),
    "base64_length": len(base64_data),
    "base64_prefix": base64_data[:30],
    "base64_data": base64_data
}
```


```python
from java.net import URL
from java.io import ByteArrayOutputStream
from java.util import Base64

url = "http://10.2.1.5:6120/pic?2d48=5489i73-=o291bp82ea*3o9=6180*8l3=6002296739t3=412**ps===112**6b9cc2628-ed2b900-17*le7-od26f5375c13&AccessKeyId=agtt3bN97IeemIUE&Expires=1796270037&Signature=DRc0uyIaJXbosg//krxBlo5YlGY="

conn = URL(url).openConnection()
conn.setConnectTimeout(10000)
conn.setReadTimeout(30000)

stream = conn.getInputStream()
out = ByteArrayOutputStream()
try:
    while True:
        b = stream.read()
        if b == -1:
            break
        out.write(b)
finally:
    stream.close()

data = out.toByteArray()
base64_data = str(Base64.getEncoder().encodeToString(data))

# 手动拼装标准 JSON（双引号），避免依赖不存在的 json 模块
output = ('{"file_size": %d, "base64_length": %d, '
          '"base64_prefix": "%s", "base64_data": "%s"}'
          % (len(data), len(base64_data), base64_data[:30], base64_data))

```

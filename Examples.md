### Articles & code
* [Build a index fund with Cira](https://axelgard.github.io/blog/cira/2020/08/20/cira-index-fund.html)
* [paper-trader template](https://github.com/AxelGard/paper-trader/blob/master/src/my_trader.py)
* [paper-trader cassandra classic](https://github.com/AxelGard/paper-trader/blob/master/src/cassandra_classic.py)
* [Cira init](https://axelgard.github.io/blog/cira/2020/08/18/cira-init.html)

### Installation
You can install by [pip](https://pypi.org/project/cira/)
```bash
pip install cira
```

### Usage
Becose the alpca trade API need a key. <br> 
You need to keep your api key in a **json file**. Cira needs the **path** to the file.

**key.json**
```json 
{
  "APCA-API-KEY-ID":"your_pub_key",
  "APCA-API-SECRET-KEY":"your_private_key"
}
```
then you can start using the lib
```python
import cira
cira.KEY_FILE = "../mypath/key.json"
cira.buy(1, "TSLA")
print(cira.get_postion())
cira.sell(1, "TSLA")

```
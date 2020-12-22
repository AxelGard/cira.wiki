# Diffrent ways of storing the API key. 

Cira has some different ways of how to store the API key. 
The code for how this is done can is in the cira/alpaca.py 

## JSON file 

One of the easy ways to store your key is to so keep it in a file. 
Cira supports JSON by default. The JSON file needs to have the following format to work with cira. 
```json
{
  "APCA-API-KEY-ID":"your_pub_key",
  "APCA-API-SECRET-KEY":"your_private_key"
}
```
Then all you need to do is to set the KEY_FILE variable. 
```python
cira.alpaca.KEY_FILE = "../mypath/key.json"
``` 

## Envoerment variable

You can use environment variables to set the API key. 

for Linux and MacOS
```bash 
export APCA_ID = "your_pub_key"
export APCA_KEY = "your_private_key"
```
The API function will check for it the environment variable. 


## Set directly 

You can set the variable directly. 

```python
cira.alpaca.APCA_API_KEY_ID = "your_pub_key"
cira.alpaca.APCA_API_SECRET_KEY = "your_private_key"
``` 


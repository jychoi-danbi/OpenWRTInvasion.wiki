# timestamp()
- Reason for making this method(function)
  - To get timestamp value easier(datetime.datetime.now().timestamp() -> timestamp())
- What does this method(function) do
  - Return timestamp value
- method(function) code
```
def timestamp(): 
  return datetime.datetime.now().timestamp()
```

# create_nonce()
- Reason for making this method(function)
  - To avoid duplicated codes for create nonce value(nonce value is a value that must be include in API request, and it has a format like "[type]_[deviceId]_[timestamp]_[random 4 digits]")
- What does this method(function) do
  - Create & return nonce value 
- method(function) code
```
def create_nonce():
  type = 0
  deviceId = '00:e0:4c:37:d4:ad'
  time = math.floor(timestamp())  # Unlike JavaScript, timestamp value shouldn't be divided with 1000
  rnd = math.floor(random.random() * 10000) # Random 4 digits
  return '_'.join([str(type), deviceId, str(time), str(rnd)]) # concatenate stings in [type]_[deviceId]_[time]_[rnd] format
```

# make_pw(password, nonce)
- Reason for making this method(function)
  - To avoid duplicated codes for create encrypted value with sha1
- What does this method(function) do
  - encrypt "[password][key]" format string, and encrypt that with nonce value and return it
- method(function) code
```
def make_pw(password, nonce):
  # hexdigest() is a function to change encrypted value to string value
  # Without this function, invalid nonce error will be occurred
  tmpPwd = hashlib.sha1(''.join([str(password), key]).encode()) # concatenate strings in [password][key] format
  return hashlib.sha1(''.join([str(nonce), tmpPwd.hexdigest()]).encode()) # concatenate strings in [nonce][tmpPwd] format
```

# extract_stok(json)
- Reason for making this method(function)
  - To extract stok value easier
- What does this method(function) do
  - Extract stok value from API response JSON value
- method(function) code
```
def extract_stok(json):
  print("Extracting stok from " + json + "...")
  tmp = json.split(";", -1)
  tmp = tmp[1].split("/", -1)
  tmp = tmp[0].split("=", -1)
  global stok # In Python, if you want to change global variable, you need to make local variable with 'global [변수 이름]' then you can change the local variable
  stok = tmp[1]
```

# router_init()
- Reason for making this method(function)
  - To help understanding router initialization easier
- What does this method(function) do
  - Get stok value, enable DHCP, set default router settings
- method(function) code
```
def router_init():
  # ---------------------------- step 1 -----------------------------------
  nonce = create_nonce()
  pw = make_pw('admin', nonce) # Xiaomi default password 'admin'
  url = ''.join(["http://miwifi.com/cgi-bin/luci/api/xqsystem/login?username=admin&logtype=2&nonce=", nonce, "&password=", pw.hexdigest(), "&init=1&privacy=1"]) # concatenate strings in http://~nonce=[nonce]&password=[password]&~ format
  r = requests.get(url)
  extract_stok(str(r.json()))
  # -----------------------------------------------------------------------

  # ---------------------------- step 2 -----------------------------------
  url = ''.join(["http://miwifi.com/cgi-bin/luci/;stok=", stok, "/api/xqnetwork/set_wan_new?wanType=dhcp&autoset=0"]) # concatenate strings in http://~stok=[stok]/api~ format
  r = requests.get(url)
  # -----------------------------------------------------------------------

  # ---------------------------- step 3 -----------------------------------
  nonce = create_nonce() # Prevent invalid nonce error
  new_pw = make_pw('xiaomi123', nonce)
  nonce = create_nonce() # Prevent invalid nonce error
  old_pw = make_pw('admin', nonce)
  url = ''.join(["http://miwifi.com/cgi-bin/luci/;stok=", stok, "/api/misystem/set_router_normal"]) # concatenate strings in http://~stok=[stok]/api~ format
  data = { # The data which will be sent in POST API request(you MUST NOT change values except name, ssid, password)
      'name': 'Xiaomi_danbi',
      'locale': '家',
      'ssid': 'xiaomi_tmp',
      'password': 'xiaomi123', # no-use temporary value(After password change, the script will update Danbi firmware)
      'encryption': 'mixed-psk',
      'nonce': nonce,
      'newPwd': new_pw.hexdigest(),
      'oldPwd': old_pw.hexdigest(),
      'txpwr': '1'
  }
  r = requests.post(url, data = data)
  # -----------------------------------------------------------------------
```
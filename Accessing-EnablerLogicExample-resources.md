Here are examples of requests and responses for 3 resources that are exposed by RAP components:

# Accessing sensor

# Actuating Air Condition (AC)

### HTTP request
```
PUT /rap/Actuators('5bbc042a4f5ab05629acc3eb') HTTP/1.1
Accept: application/json
Content-Type: application/json
x-auth-timestamp: 1539345461000
x-auth-1: {"token":"eyJhbGciOiJFUzI1NiJ9.eyJ0dHlwIjoiSE9NRSIsInN1YiI6ImVwcCIsImlwayI6Ik1Ga3dFd1lIS29aSXpqMENBUVlJS29aSXpqMERBUWNEUWdBRVRZYjlZRzFLUDNYQnpaVnh0U2d4bUlaSzNJSFRJLzRZR0VuQXN2WjJZcWwveU81Qm14Mkx1SnZIcHVwSVFSZkpodVByQWliZGR5TGQ1LzNQT2FhRUNBPT0iLCJpc3MiOiJ4bmdlbmFibGVyIiwiZXhwIjoxNTM5MzQ1NTA1LCJpYXQiOjE1MzkzNDU0NDUsImp0aSI6IjkwNzE4NTgzNSIsInNwayI6Ik1Ga3dFd1lIS29aSXpqMENBUVlJS29aSXpqMERBUWNEUWdBRW1IWnF0Q0puT0xNaG50WHhCMlhvTDlBNUpiKzNTTlFOalZwWWJKREVtNWhWN1ZOWFZhU3ZHZkcrOXlzMTFXVnV2bXNqditVSGU0c2RIejlrb1UraDVBPT0ifQ.EePzKWkzgu_vUpV9swdX_WlbW-F4pYBfNEhJDCnUXyQZruGevZz5T9fDfMkxIjl0ER0e6PMR4Y-Obnd_LdrwLg","authenticationChallenge":"eyJhbGciOiJFUzI1NiJ9.eyJqdGkiOiIxMzQxMTcyODUyIiwic3ViIjoiOTA3MTg1ODM1IiwiaXNzIjoiZXBwIiwiaXBrIjoiTUZrd0V3WUhLb1pJemowQ0FRWUlLb1pJemowREFRY0RRZ0FFbUhacXRDSm5PTE1obnRYeEIyWG9MOUE1SmIrM1NOUU5qVnBZYkpERW01aFY3Vk5YVmFTdkdmRys5eXMxMVdWdXZtc2p2K1VIZTRzZEh6OWtvVStoNUE9PSIsImhhc2giOiJhMmYwNjJhOWMyNWI1YmVmODM0OTE3ZTM2YjkyOGMyMWZjNmY2ZjEyYjhkZGJhNmU0NzZlODYxNTRhODliNmZhIiwiaWF0IjoxNTM5MzQ1NDYxLCJleHAiOjE1MzkzNDU1MjF9._HvP_tNO0nGglGywk8bkA_crBUTtK_jU0EdTXs_rs9Cjh0lyqrlPnyrPQR-ncZ7vVzJYECNCeRhW24ePmhe42Q","clientCertificate":"","clientCertificateSigningAAMCertificate":"","foreignTokenIssuingAAMCertificate":""}
x-auth-size: 1
User-Agent: Java/1.8.0_171
Host: 2c1db636.ngrok.io
Content-Length: 35

{ "OnOffCapability":[{"on":false}]}
```

### HTTP response
```
HTTP/1.1 204 
Server: nginx/1.15.2
Date: Fri, 12 Oct 2018 11:57:44 GMT
Content-Type: application/json;charset=UTF-8
Connection: keep-alive
Access-Control-Allow-Methods: OPTIONS, GET, POST, PUT
Access-Control-Allow-Headers: Origin, Content-Type, X-Auth-Token
x-auth-response: eyJhbGciOiJFUzI1NiJ9.eyJoYXNoIjoiMGYzMzdiYzM2ZjZjYTcxY2E1NmEzZmVlNGIzNzE0MWY0YWZiMGY0NzY3ZmRhODM5ZDgxNThhNjhkYjhhZmY2MyIsInRpbWVzdGFtcCI6IjE1MzkzNDU0NjQ1MjMifQ.qW8c9YXXMgncRptcAJiP_1oiKl3imsDqQiyL_nQrlgPYh7ns5H2V5j3nfHHC5T2OEtDeLzLRZLKWyZIUoSearA
```
# Invoking service
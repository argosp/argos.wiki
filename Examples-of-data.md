**1. Example of received devices by "devices" graphQL query from the server:**

Devices query

```
{
devices(experimentId: "5db1671babba6ca233b69883", deviceTypeKey: "4d1ec9e2-6a28-49d9-aa09-10a7d65e5733") {
    id
    key
    name
    properties {
      key
      val
    }
  }
}
```

Received devices
```
{ 
   "data":{ 
      "devices":[ 
         { 
            "id":"345345",
            "key":"5db1671babba6ca233b69883_1573905484973",
            "name":"345345",
            "properties":[ 
               { 
                  "key":"619afb54-35c5-4844-9910-4261ca9fc77a",
                  "val":"45345"
               }
            ]
         },
         { 
            "id":"AAAAAAAA",
            "key":"5db1671babba6ca233b69883_1573905452774",
            "name":"AAAAAAAAAAAA",
            "properties":[ 
               { 
                  "key":"619afb54-35c5-4844-9910-4261ca9fc77a",
                  "val":"AAAAAAAAAAAAA"
               }
            ]
         },
         { 
            "id":"123123",
            "key":"5db1671babba6ca233b69883_1573905490653",
            "name":"123123",
            "properties":[ 
               { 
                  "key":"619afb54-35c5-4844-9910-4261ca9fc77a",
                  "val":"123123"
               }
            ]
         }
      ]
   }
}
```

**2. Example of received trials by "trials" graphQL query from the server:**

Trials query

```
{
  trials(experimentId: "5db1671babba6ca233b69883", trialSetKey: "170c2749-2990-43d1-a9a8-fc5555f34c7a") {
    id
    key
    name
    created
    status
    numberOfDevices
    properties {
      key
      val
    }
  }
}
```

Received trials
```
{ 
   "data":{ 
      "trials":[ 
         { 
            "id":"45",
            "key":"5db1671babba6ca233b69883_1574154765656",
            "name":"erg",
            "created":"2019-10-23T08:49:23.614Z",
            "status":"new",
            "numberOfDevices":0,
            "properties":[ 
               { 
                  "key":"dd7e6b50-b793-4712-ac23-ba0a3a818299",
                  "val":"ret"
               },
               { 
                  "key":"82fe0e5d-ca09-4375-8865-8fa083c8aae1",
                  "val":"xcv"
               }
            ]
         },
         { 
            "id":"23234",
            "key":"5db1671babba6ca233b69883_1574154756796",
            "name":"3453",
            "created":"2019-11-19T09:12:38.062Z",
            "status":"new",
            "numberOfDevices":0,
            "properties":[ 
               { 
                  "key":"dd7e6b50-b793-4712-ac23-ba0a3a818299",
                  "val":"sdfsdf"
               },
               { 
                  "key":"82fe0e5d-ca09-4375-8865-8fa083c8aae1",
                  "val":"wqrwq"
               }
            ]
         },
         { 
            "id":"tyu",
            "key":"5db1671babba6ca233b69883_1574154773969",
            "name":"567",
            "created":"2019-11-19T09:12:55.124Z",
            "status":"new",
            "numberOfDevices":0,
            "properties":[ 
               { 
                  "key":"dd7e6b50-b793-4712-ac23-ba0a3a818299",
                  "val":"hgj"
               },
               { 
                  "key":"82fe0e5d-ca09-4375-8865-8fa083c8aae1",
                  "val":"rtyrty"
               }
            ]
         }
      ]
   }
}
```
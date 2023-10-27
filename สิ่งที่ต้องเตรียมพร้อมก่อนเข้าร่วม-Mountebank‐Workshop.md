Welcome to the mountebank-workshop wiki!






| Tool | Version | Description  |
| ------: | :------: | ---------: |
|  Node.js|  20.9.0 |    Node.js Tool ที่ทำหน้าที่เป็น Web Server   |
|  mountebank|  2.2.1 |    Tool ที่สามารถช่วยจำลอง API เพื่อใช้ในการทดสอบการทดสอบ Automation Test   |
|  postman  |  10.18.8  |  Tool ที่สามารถใช้ในการทดสอบการทดสอบ Automation Test |
|  Visual Studio Code  |  1.83  |  โปรแกรมแก้ไขซอร์สโค้ดที่พัฒนาโดยไมโครซอฟท์สำหรับ Windows, Linux และ macOS |

## วิธีดาวน์โหลดและติดตั้ง Node.js
สามารถดาวน์โหลดและติดตั้งบนเครื่อง Windows, Mac และ Linux [ดาวน์โหลดและติดตั้งที่นี่](https://nodejs.org/en/download)

## วิธีดาวน์โหลดและติดตั้ง mountebank
สามารถดาวน์โหลดและติดตั้งบนเครื่อง Windows, Mac และ Linux [ดาวน์โหลดและติดตั้งที่นี่](https://www.mbtest.org/releases/v2.2.1)

## วิธีดาวน์โหลดและติดตั้ง postman
สามารถดาวน์โหลดและติดตั้งบนเครื่อง Windows, Mac และ Linux [ดาวน์โหลดและติดตั้งที่นี่](https://www.postman.com/downloads/)
## วิธีดาวน์โหลดและติดตั้ง Visual Studio Code
สามารถดาวน์โหลดและติดตั้งบนเครื่อง Windows, Mac  [ดาวน์โหลดและติดตั้งที่นี่](https://code.visualstudio.com/download)

## วิธีใช้งาน mountebank เบื้องต้น

1. สร้างไฟล์ imposter.json 
1. เปิดไฟล์ ใน Visual Studio Code 
1. ตั้งค่าไฟล์ โดย
```java
    {"imposters": [
        {
            "port": 8080,
            "protocol": "http",
            "name": "login",
            "stubs": [
]
}
]
}

``` 
4. ตั้ง request ใน stubs 


```Java
                       
"predicates": [
                        {
                            "caseSensitive": true,
                            "deepEquals": {
                                "method": "POST"
                            }
                        },
                        {
                            "caseSensitive": true,
                            "deepEquals": {
                                "path": "/oauth/login"
                            }
                        },
                        {
                            "caseSensitive": true,
                            "equals": {
                                "body": {
                                    "username": "InwZa007",
                                    "password": "12345678"
                                }
                            }
                        }. 
```


5. ตั้งค่า response ใน stubs  


```java
"responses": [
                        {
                            
                        {
                            "is": {
                                "statusCode": 400,
                                "body": {
                                    "serviceCode": 1,
                                    "serviceMessage": "User Password ผิด",
                                    "serviceDateTime": ""
                                },
                                "_mode": "text",
                                "_proxyResponseTime": 451
                            },
                            "_behaviors": {
                                "wait": 451
                            }
                        }
                    ]
```

6. เมื่อพร้อมแล้วใช้คำสั่งเพื่อเริ่มทำงานโดย ``mb start --configfile imposters.json``


Code
```Java

{
    "imposters": [
        {
            "port": 8080,
            "protocol": "http",
            "name": "login",
            "stubs": [
                {
                    "predicates": [
                        {
                            "caseSensitive": true,
                            "deepEquals": {
                                "method": "POST"
                            }
                        },
                        {
                            "caseSensitive": true,
                            "deepEquals": {
                                "path": "/oauth/login"
                            }
                        },
                        {
                            "caseSensitive": true,
                            "equals": {
                                "body": {
                                    "username": "InwZa007",
                                    "password": "12345678"
                                }
                            }
                        }
                    ],
                    "responses": [
                        {
                            "is": {
                                "statusCode": 200,
                                "body": {
                                    "serviceCode": 0,
                                    "serviceMessage": "",
                                    "serviceDateTime": "",
                                    "accessToken": "loginสำเร็จ",
                                    "userName": "11223",
                                    "prefixNameTh": "นาย",
                                    
                                    "firstNameTh": "สุภคี",
                                    
                                    "email": "",
                                    "tel": ""
                                },
                                "_mode": "text",
                                "_proxyResponseTime": 451
                            },
                            "_behaviors": {
                                "wait": 451
                            }
                        },
                        {
                            "is": {
                                "statusCode": 400,
                                "body": {
                                    "serviceCode": 1,
                                    "serviceMessage": "User Password ผิด",
                                    "serviceDateTime": ""
                                },
                                "_mode": "text",
                                "_proxyResponseTime": 451
                            },
                            "_behaviors": {
                                "wait": 451
                            }
                        }
                    ]
                }
            ]
        }
    ]

        
    

}

```







                      






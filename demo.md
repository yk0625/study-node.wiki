# api划转接口文档

## 概述
客户端向服务端调用API接口时，需要先进行安全认证，分为以下几个步骤：

- 客户端将参数以JSON的方式向服务端发送请求
- 服务端接收到请求，解析参数，进行校验，返回结果
- 客户端接受返回的结果，判断是否调用成功

## 1. 划转充币

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/deposit

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| m_name  | string  | 用户名  | 例如： 15531301234  |
| currency  | string  | 币种  | 例如： ETH |
| transferNum  | string  | 划转数量  | 例如：0.1  |
| tradeID  | string  | 客户端交易ID  | 例如：664395  |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&currency=ETH&m_name=15531301234&sign_type=MD5&timestamp=1536551836&transferNum=0.1&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"m_name":"15531301234","currency":"ETH","transferNum":"0.1","tradeID":"664395","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```
4、客户端需提供接口用于检测请求合法性
```
   HTTP请求方式：GET
   URL: 服务端IP + /o/api/checkDeposit
   请求参数:{"acceptUserID": "664395","currency": "ETH","sign_type": "MD5","timestamp": "1536549729","sign": "b708c5343202b6cf3798cb6e9826"}
   参数说明:客户端返回账户币种的可用余额
   请求成功示例：{"state":1,"msg":"success","data":"0.5"}
   请求失败示例：{"state":-1,"msg":"PARAMS_ERROR"}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
```

- 请求成功示例
```
{"state":1,"msg":"success"}
```

- 请求失败示例
```
{"state":-1,"msg":"PARAMS_ERROR"}
```

## 2. 划转提币

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/withdraw

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| m_name  | string  | 用户名  | 例如： 15531301234  |
| currency  | string  | 币种  | 例如： ETH |
| transferNum  | string  | 划转数量  | 例如：0.1  |
| tradeID  | string  | 客户端交易ID  | 例如：664395  |
| fundPwd  | string  | 资金密码  | 例如：123456  |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&currency=ETH&fundPwd=123456&m_name=15531301234&sign_type=MD5&timestamp=1536551836&transferNum=0.1&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"m_name":"15531301234","currency":"ETH", "fundPwd":"123456", "transferNum":"0.1","tradeID":"664395","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```
4、客户端需提供接口用于检测请求合法性
```
   HTTP请求方式：GET
   URL: 服务端IP + /o/api/checkWithdraw
   请求参数:{"acceptUserID": "664395","currency": "ETH","sign_type": "MD5","timestamp": "1536549729","sign": "b708c5343202b6cf3798cb6e9826"}
   参数说明:客户端返回账户币种的可用余额
   请求成功示例：{"state":1,"msg":"success","data":"0.5"}
   请求失败示例：{"state":-1,"msg":"PARAMS_ERROR"}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
```

- 请求成功示例
```
{"state":1,"msg":"success"}
```

- 请求失败示例
```
{"state":-1,"msg":"PARAMS_ERROR"}
```

## 3. 校验账户信息合法性

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/checkDeposit

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| account  | string  | 用户名  | 例如： 15531301234  |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&account=15531301234&sign_type=MD5&timestamp=1536551836&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"account":"15531301234","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
    data: 响应对象, true 表示账户信息正常
```

- 请求成功示例
```
{"state":1,"msg":"success", "data":true}
```

- 请求失败示例
```
{"state":-1,"msg":"PARAMS_ERROR"}
```

## 4. 查询充值记录

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/coinRecharge

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| tradeID  | string  | 客户端交易ID  | 例如：664395  |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&tradeID=664395&sign_type=MD5&timestamp=1536551836&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"account":"tradeID","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
    data: 响应对象, true 表示订单已存在, false 表示订单不存在
```

- 请求成功示例
```
{"state":1,"msg":"success", "data":true}
```

- 请求失败示例
```
{"state":-1,"msg":"success", "data":false}
```

## 5. 查询提币记录

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/coinWithdraw

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| tradeID  | string  | 客户端交易ID  | 例如：664395  |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&tradeID=664395&sign_type=MD5&timestamp=1536551836&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"account":"tradeID","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
    data: 响应对象, true 表示订单已存在, false 表示订单不存在
```

- 请求成功示例
```
{"state":1,"msg":"success", "data":true}
```

- 请求失败示例
```
{"state":-1,"msg":"success", "data":false}
```

## 6. 查询账户可用资产

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/fundAssetsInfo

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| m_name  | string  | 用户名  | 例如： 15531301234  |
| currency  | string  | 币种  | 例如： ETH |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&m_name=15531301234&currency=ETH&sign_type=MD5&timestamp=1536551836&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"m_name":"15531301234", "currency":"ETH", "api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
    data: 响应对象, true 表示订单已存在, false 表示订单不存在
```

- 请求成功示例
```
{"state":1,"msg":"success", "data":"100.22"}
```

- 请求失败示例
```
{"state":-1,"msg":"PARAMS_ERROR", "data":null}
```

## 7. 查询账户邀请人

### 客户端发送请求
- HTTP请求方式：POST
- URL: 服务端IP + /api/{client}/accountIntroduce

- 参数说明:

|  参数 | 类型  | 描述  | 举例  |
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 保存在客户端，无论何时都请勿向其它人透露  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| m_name  | string  | 用户名  | 例如： 15531301234  |
| direction  | string  | 方向  | 例如： up , down (不传则查询上下级) |
| level  | string  | 级别  | 例如： 3 (限制最大5级) |
| sign_type  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
```
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&m_name=15531301234&direction=up&level=3&sign_type=MD5&timestamp=1536551836&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
```
2、MD5加密后截取前28位获取签名sign,例如：
```
b708c5343202b6cf3798cb6e9826
```
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
```
{"m_name":"15531301234","direction":"up","level":"3","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
```

### 服务端返回请求
```
    state: 请求状态, 1 表示成功, -1 表示失败
    msg: 请求响应消息
    data: 响应对象
```

- 请求成功示例
```
{
	"state": 1,
	"msg": "success",
	"data": {
		"up":[
			{"m_id": 101, "m_name":"haha", "level":"1"},
			{"m_id": 102, "m_name":"hehe", "level":"2"},
			{"m_id": 103, "m_name":"heihei", "level":"3"}
		],
		"down":[
			{"m_id": 1, "m_name":"haha1", "level":"1"},
			{"m_id": 2, "m_name":"haha2", "level":"1"},
			{"m_id": 4, "m_name":"haha4", "level":"2"},
			{"m_id": 5, "m_name":"haha5", "level":"2"},
			{"m_id": 7, "m_name":"haha7", "level":"3"},
			{"m_id": 8, "m_name":"haha8", "level":"3"}
		]
	}
}
```

- 请求失败示例
```
{"state":-1,"msg":"PARAMS_ERROR", "data":null}
```
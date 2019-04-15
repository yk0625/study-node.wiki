# api充币接口文档

## 概述

## 客户端发送请求

- HTTP请求方式：POST
- URL: 服务端IP + /o/api/deposit
- 参数说明:

POST 转入资金
47.75.218.160:8080/payment/addFundAssets
m_name 用户名
currency 币种
transferNum 划转数量
apikey apiKey
signType "MD5"
timestamp 时间戳
sign 签名得到的字符串
**|  参数 | 类型  | 描述  | 举例  |**
| ------------ | ------------ | ------------ | ------------ |
| api_key  | string  | 通过该http://ip/m/apitoken接口获得  | 例如：13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9  |
| m_name  | string  | 用户名  | 例如： 15531301234  |
| currency  | string  | 币种  | 例如： eth |
| transferNum  | string  | 划转数量  | 例如：0.1  |
| signType  | string  | 使用api_secret对请求参数进行签名的方法，目前支持MD5、HmacSHA256，注意大小写  | 例如：MD5  |
| timestamp  | string  | 时间戳，精确到秒，请求发送时间不得超过15s，否则无效  | 例如：1536549729  |
| sign  | string  | 使用上述参数和apiSecret进行签名产生的结果  | 例如：b708c5343202b6cf3798cb6e9826  |

- 生成签名
1、将上述参数的key根据ASCII码表以升序进行排序，然后以key=value的形式，参数之间用&拼接，使用MD5加密，长度截取前28，例如：
``
api_key=13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9&currency=eth&m_name=15531301234&signType=MD5&timestamp=1536551836&transferNum=0.1&apiSecret=648EBDD301FFE2485D7BEC4B1E1AB0EE
``
2、MD5加密后生成28位签名sign,例如：
``
b708c5343202b6cf3798cb6e9826
``
3、将上述参数拼接后以JSON的格式发送到服务端，注意：apiSecret不需要传送至服务端，例如：
``
{"m_name":"15531301234","currency":"eth","transferNum":"0.1","api_key":"13vc16c3-6e80-4e72-b9ef-fc5b9d8c28a9","sign":"b708c5343202b6cf3798cb6e9826","sign_type":"MD5","timestamp":1536551836}
``

- 请求成功示例
``
{"state":1,"msg":"success"}
``
- 请求失败示例
``
{"state":-1,"msg":"PARAMS_ERROR"}
``
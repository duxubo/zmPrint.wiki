# 哲盟POS API







## 修订历史

| 版本号 | 修订时间   | 修订人 | 修订内容                                                     |
| ------ | ---------- | ------ | ------------------------------------------------------------ |
| 1.0    | 2020-05-28 | 杜旭波 | 创建                                                         |
| 1.1    | 2020-11-28 | 杜旭波 | randAppendJobno修改为废弃参数，不建议使用；<br/>增加打单接口请求示例；2.6 所有接口请求方式为表单提交 |
| 1.1.1  | 2020-12-21 | 杜旭波 | POS 打单接口增加空字符串传参要求说明                         |
| 1.1.2  | 2020-12-22 | 杜旭波 | 增加单件信息描述，非必填；单不传该数据时，会根据接口自动处理根据件数生成 |
| 1.1.3   | 2021-07-13 | 杜旭波 | 增加税号列表处理栏位 |
| 1.1.4   | 2021-08-27| 杜旭波 | 增加货物类型必填 |
| 1.1.5   | 2021-09-16| 杜旭波 |增加get请求时，需要把？后的参数参与签名计算否则报非法请求 |
| 1.1.6   | 2021-10-25| 杜旭波 |签名计算参考demo url说明 |
| 1.1.7   | 2021-10-25| 杜旭波 |调用url 参考文档中的生产url 不要直接使用demo中的url |
| 1.1.8   | 2021-12-31| 杜旭波 |统一重量单位kg  尺寸单位cm|

## 1 接口URL 说明



生产（Live） URL： http://121.37.214.18:8001/pos-web/

账号(appKey)：物流公司提供

秘钥(appSecret)：物流公司提供



## 2.签名计算规则

##  [参考demo URL] https://gitee.com/adxb/zmPrint

### 2.1. 获取token 

> 2.1.1.调用服务接口 （{URL}/auth/access/token），传入分配好的appKey和appSecret,验证通过后返回access token
>
> 2.1.2. 调用其他接口时需要带有此token

### 2.2. 计算签名

> 2.2.1. 拼接所有参数（表单参数和http header原始值） ，将所有参数自然排序，然后做拼接（参数无值的无需拼接）。如： a=1&b=2&c=3&d=4
>
> 2.2.2. 将已经拼接好的参数字符串Base64. 如：Base64(str)
>
> 2.2.3. 将Base64后的字符串+appSecret做MD5。 如：MD5（Base64(str)+appSecret）
>
> 2.2.4. 将MD5后的字符串转换成大写

### 2.3. token解析

> 2.3.1. http header 中存在三个参数 token，sign，version；token 并非真正的token，只是在原始token基础之上做了层伪装。
>
> 2.3.2.  token组成： 
> {"timestamp":1584953245407,"nonce":"slnkda","token":"b535e97f-2293-4b8c-8bdd-b2e9fa96aa77"}
>timestamp 为当前时间戳;   nonce 可以固定slnkda;  token取2.1返回
>
> 2.3.3. 将组装token进行Base64. 如：Base64(token)
>
> 2.3.4. 将 "a"->"-","c"->"#","x"->"^","M"->"$"字符替换

### 2.4. http header 组成 

> 
>
> http header 组成  (获取token以外的接口需要添加以下头信息)
>
> 2.4.1. token 伪装后的值
>
> 2.4.2. sign 签名
>
> 2.4.3. version 客户端版本

### 2.5   所有接口请求方式为表单提交



## 3获取Token接口说明
> 请求地址： {URL}/auth/access/token/
>
> 一定要查看修订历史
> 请求方式：POST

### 请求参数

| 字段名 | 类型 | 长度 | 校验 | 说明 |
| ------ | ---- | ---- | ---- | ---- |
| appKey | String |      | 必填 | 账号 |
| appSecret | String |      | 必填 | 秘钥 |



### 响应参数 

|字段名|类型|长度|校验|说明|
| ------ | ---- | ---- | ---- | ---- |
|result_code|Integer|||成功为0，失敗非0|
|message|String|||异常描述|
|body|String|||返回的token|

### 返回示例

> //异常返回
> {
>     "message":"AppKey或AppSecret错误,请检查！",
>     "result_code":1001
> }
> // 成功返回
> {
>     "body":"6e2d0d18-4739-4fb4-bd7c-0677b12c80dd",
>     "message":"请求成功",
>     "result_code":0
> }
>
> #### 注意事项：toke有效期 4个小时，失效后请重新获取

## 4POS打单接口说明

### 请求地址

> 请求地址：{URL}/print/
>
> 请求方式：POST
>
> 

### 请求参数

| 字段名          | 类型        | 长度 | 校验 | 说明                                                         |
| --------------- | ----------- | ---- | ---- | ------------------------------------------------------------ |
| coid            | String      |      | 必填 | 物流公司编码(哲盟物流公司编码)                               |
| clno            | String      |      | 必填 | 物流公司客户编码                                             |
| hubInCode       | String      |      | 必填 | 指定路线编码                                                 |
| jobno           | String      |      | 必填 | 运单号码                                                     |
| reCompany       | String      |      |      | 收件公司                                                     |
| reCountryCode   | String      |      |      | 收件国家简码                                                 |
| reCountry       | String      |      |      | 收件国家名称                                                 |
| reState         | String      |      |      | 收件州省                                                     |
| reAddr          | String      |      |      | 收件地址1                                                    |
| reAddr2         | String      |      |      | 收件地址2                                                    |
| reAddr3         | String      |      |      | 收件地址3                                                    |
| reZip           | String      |      |      | 收件邮编                                                     |
| reCity          | String      |      |      | 收件城市                                                     |
| reConsinee      | String      |      |      | 收件人                                                       |
| reTel           | String      |      |      | 收件电话                                                     |
| sdCompany       | String      |      |      | 寄件公司                                                     |
| sdCountryCode   | String      |      |      | 寄件国家简码                                                 |
| sdCountry       | String      |      |      | 寄件国家名称                                                 |
| sdState         | String      |      |      | 寄件州省                                                     |
| sdAddr          | String      |      |      | 寄件地址1                                                    |
| sdAddr2         | String      |      |      | 寄件地址2                                                    |
| sdAddr3         | String      |      |      | 寄件地址3                                                    |
| sdCity          | String      |      |      | 寄件城市                                                     |
| sdZip           | String      |      |      | 寄件邮编                                                     |
| sdName          | String      |      |      | 寄件联系人                                                   |
| sdTel           | String      |      |      | 寄件电话                                                     |
| pcs             | Integer     |      |      | 件数                                                         |
| shipWeig        | Double(x,3) |      |      | 重量                                                         |
| packing         | String      |      |      | 包装类型（WPX:包裹；DOC:文件）                               |
| packagingType   | String      |      |      | 包装方式:联邦接口特有(物流公司提供)                          |
| descrType       | String      |      |必填  | 货物类型 EDI 针对做配置(物流公司提供)                        |
| contents        | String      |      |      | 英文品名1                                                    |
| contentsCn      | String      |      |      | 中文品名                                                     |
| decValue        | Integer     |      |      | 申报价值                                                     |
| codCharge       | Integer     |      |      | 代收款                                                       |
| remark          | String      |      |      | 备注                                                         |
| randAppendJobno | Integer     |      |      | 调用代理接口前随机运单号(是具体代理接口而定) 1 随机      不要使用 |
| invoice[]       |             |      |      |                                                              |
| eDescrNamee     | String      |      | 有invoice数据时必填 | 英文品名                                                     |
| descrName       | String      |      |      | 中文品名                                                     |
| origin          | String      |      |      | 原产地                                                       |
| hsCode          | String      |      |      | 海关编码                                                     |
| qty             | Integer     |      |      | 数量                                                         |
| price           | Double(x,3) |      |      | 单价                                                         |
| totalPrice      | Double(x,3) |      |      | 小计                                                         |
| unit            | String      |      |      | 计量单位                                                     |
| gWeig           | Double(x,3) |      |      | 净重                                                         |
| nWeig           | Double(x,3) |      |      | 毛重                                                         |
| pieces[]        |             |      | 可选 | 单件信息                                                     |
| piece_id        | String      |      |      | 序列（数值型字符串）                                         |
| n_weig          | Double(x,3) |      |      | 毛重                                                         |
| g_weig          | Double(x,3) |      |      | 净重                                                         |
| length          | String      |      |      | 长（数值型字符串）                                           |
| width           | String      |      |      | 宽（数值型字符串）                                           |
| height          | String      |      |      | 高（数值型字符串）                                           |
| reCctaxNo       | String      |      |      | 收件税号  [税号传参要求taxNoList节点 reCCtaxNo后续会废弃]                                                   |
| taxNoList[]             |  | array     |     |                                             |
|  owner              | string     | 有税号数据时必填|    | 寄件sd/收件re                                                |
|  no                | string     |有税号数据时必填 |   | 税号                                                         |
|  type              | string     | |   | 税号类型EOR/VAT/SDT/IOSS ....                                |
| issuerCountryCode  | string     | |   | 发行国家简码                                                 |

### 响应参数

| 字段名           | 类型     | 长度 | 校验 | 说明                                                         |
| ---------------- | -------- | ---- | ---- | ------------------------------------------------------------ |
| airwayBillNumber | String   |      |      | 转单号                                                       |
| downLoadUrls     | String[] |      |      | 返回的label下载地址                                          |
| messageReference | String   |      |      | 请求返回唯一标识 无论成功失败都会返回                        |
| pieceMarks       | String[] |      |      | 转单子单集合                                                 |
| invoiceLabel     | String[] |      |      | 发票URL                                                      |
| copyLabel        | String[] |      |      | 备份联URL                                                    |
| resultReturnMode | int      |      |      | 结果返回方式1 实时   0 异步获取;如果是异步返回一定会返回这个栏位,实时则不应返回,异步返回的接口需要调用 |
| mapping          | Map      |      |      | 子单和对应的labeL地址对应关系(内部使用)                      |
| conditionData    | String   |      |      | 异常说明                                                     |
| warnings         | Map[]    |      |      | key 警告编码   desc 警告说明 可能存多个                      |
| flag             | Int      |      |      | 0 表示成功   非0 表示异常                                    |

### 请求示例

> body1="{\"coid\":\"mge\",\"clno\":\"YAF\",\"hubInCode\":\"大陆DHL-A\",\"jobno\":\"2020123\",\"reCompany\":\"WEST\",\"reCountryCode\":\"US\",\"reCountry\":\"US\",\"reState\":\"NY\",\"reAddr\":\"5623LGHDKHGKGFHHHGNEWYORKNY\",\"reAddr2\":\"\",\"reZip\":\"10001\",\"reCity\":\"NEWYORK\",\"reConsinee\":\"WEST\",\"reTel\":\"5642256521\",\"reCctaxNo\":\"\",\"sdCompany\":\"SZGMCOLTD\",\"sdCountryCode\":\"CN\",\"sdCountry\":\"CN\",\"sdState\":\"BAOAN\",\"sdAddr\":\"11Blocks202HuangtianJinbiIndustrialZone,BaoanDistrict,ShenzhenCity\",\"sdAddr2\":\"\",\"sdAddr3\":\"\",\"sdCity\":\"SZ\",\"sdZip\":\"518102\",\"sdName\":\"SZGMCOLTD\",\"sdTel\":\"13510522499\",\"pcs\":1,\"shipWeig\":0.5,\"packing\":\"WPX\",\"packagingType\":\"\",\"descrType\":\"\",\"contents\":\"\",\"contents2\":\"\",\"contents3\":\"\",\"contentsCn\":\"\",\"decValue\":10,\"codCharge\":222,\"remark\":\"\",\"randAppendJobno\":1,\"pieces\":[{\"gWeig\":50,\"height\":100,\"length\":150,\"nWeig\":50,\"pieceId\":\"0\",\"width\":100}],\"invoice\":[{\"eDescrNamee\":\"SHOES\",\"descrName\":\"鞋子\",\"hsCode\":\"000000\",\"qty\":1,\"price\":10,\"totalPrice\":10,\"unit\":\"\",\"gWeig\":0.02,\"nWeig\":0.02}],
"taxNoList": [ { "no": "001", "owner": "re", "source": "print", "type": "DAN" }, { "no": "001", "owner": "sd", "source": "print", "type": "SDT" } ]}"

### 返回示例

> {
> "body":{
>   "airwayBillNumber":"392649458390",
>   "downLoadUrls":[ http://43.247.68.249:20300/group1/M00/1uAe7TTAAAfe79FvlY069.PDF,
> http://43.247.68.249:20300/group1/M00/161AXuAaLKuAAA0tCNaTfk942.PDF,
> http://43.247.68.249:20300/group1/M00/Iy161AXuAAkH9AAAff_E-c84009.PDF
> ],
>   "mapping":{
>    "392649460850":"http://43.247.68.249:20300/group1/M00/1uAe7TTAAAfe79FvlY069.PDF",
>    "392649458390":"http://43.247.68.249:20300/group1/M00/161AXuAaLKuAAA0tCNaTfk942.PDF",
>    "392649460106":"http://43.247.68.249:20300/group1/M00/Iy161AXuAAkH9AAAff_E-c84009.PDF"
>   },
>   "messageReference":"c879ef2e150d4c15ae15ab6dxd4db8c",
>   "pieceMarks":["392649458390","392649460850","392649460106"],
> “resultReturnMode”:1,
>  },
> “flag”:0,
> "warnings":[
>             {
>                 "desc":"偏远",
>                 "key":"warn001"
>             }
>         ]，
>  "message":"请求成功",
> "result_code":0
> }

###  注意事项:

> 	针对返回栏位对外接口只能使用上述描述的非内部使用栏位,其他栏位不建议使用
>
> 	针对收件地址1 收件地址2  收件地址3 
>
> 	如果代理支持3个栏位,就原样传参
>
> 	如果代理只支持收件地址1 那么就会拼接三个栏位传给代理
>
> 	如果代理支持收件地址1 收件地址2 那么就会把收件地址3拼接给收件地址2
>
> 	针对寄件地址1 寄件地址2  寄件地址3 
>
> 	如果代理支持3个栏位,就原样传参
>
> 	如果代理只支持寄件地址1 那么就会拼接三个栏位传给代理
>
> 	如果代理支持寄件地址1 寄件地址2 那么就会把寄件地址3拼接给寄件地址2
>
> 	重量单位默认KG  
>
>
> 	哲盟只会默认保留标准参数栏位,如果不能满是业务需求,调用方和物流公司沟通开放非标准栏位
>
> 	哲盟代理打单平台提供统一接口,访问不同代理,如果需要对应代理接口参数 栏位  长度  必填信息
>
> 以及物流公司配置的各种下拉选项参数,需要单独获取接口文档
>
> 	针对空字符串数据，要求置空（null /nil）或不传该栏位，否则不会默认赋值（不要传空字符串“”）
>
> 	返回参数warnings警告信息 如果有返回则要求提示出来，如偏远。。。
>
> 	最终解释权归哲盟所有





## 5异步获取打单结果接口

### 请求地址

> 请求地址：{URL}/result/messageReference
>
> 请求方式：POST  
>
> 

### 请求参数

|字段名|类型|长度|校验|说明|
| ------ | ---- | ---- | ---- | ---- |
|messageReference|String|||请求返回唯一标识 逗号分隔 |

### 响应参数

|字段名|类型|长度|校验|说明|
| ------ | ---- | ---- | ---- | ---- |
|airwayBillNumber|String|||转单号|
|downLoadUrls|String[]|||返回的label下载地址|
|messageReference|String|||请求返回唯一标识 无论成功失败都会返回|
|pieceMarks|String[]|||转单子单集合|
|invoiceLabel|String[]|||发票URL |
|copyLabel|String[]|||备份联URL|
|resultReturnMode|int|||结果返回方式1 实时   0 异步获取;如果是异步返回一定会返回这个栏位,实时则不应返回,异步返回的接口需要调用|
|mapping|Map|||子单和对应的labeL地址对应关系(内部使用)|
|conditionData|String|||异常说明|



### 请求示例

>  http://localhost:8991/web/result/messageReferencemessageReference=eb65912dc9ff4ab98a6100e74b5c7251%2C41ab6556bee84b5ea8a902b8f1ededa9



### 返回示例



> 异常返回
> {
> 	"body":[
> 		{
> 			"conditionCode":"1",
> 			"conditionData":"Faultexecute_callinterface_exception",
> 			"flag":1,
> 			"invoiceLabel":"",
> 			"isPlt":"N",
> 			"mergeLabelUrl":"",
> 			"messageReference":"3402071430d44872a9f718b7503d86",
> 			"orderId":""
> 		}
> 	],
> 	"message":"请求成功",
> 	"result_code":0
> }



> 成功返回
> {
>	"body":[
> 		{
> 			"airwayBillNumber":"840817102",
> 			"conditionCode":"",
> 			"downLoadUrls":"http://43.247.68.249:20300/group1/MqALOAZPnkAAAk9J-EiJE002.pdf",
> 			"flag":0,
> 			"invoiceLabel":"",
> 			"isPlt":"",
> 			"mergeLabelUrl":"",
> 			"messageReference":"41ab6556bee84b5ea8902b8f1ededa9",
> 			"orderId":"",
> 			"pieceMarks":"JD0146000078357592"
> 		},
> 		{
> 			"airwayBillNumber":"840811893",
> 			"conditionCode":"",
> 			"downLoadUrls":"http://43.247.68.249:20300/group1/M00/03KgIy15p_4yAFGMOAk5XQx11c871.pdf",
> 			"flag":0,
> 			"invoiceLabel":"",
>			"isPlt":"",
> 			"mergeLabelUrl":"",
> 			"messageReference":"eb65912dc9ff4ab98a61e74b5c7251",
> 			"orderId":"",
> 			"pieceMarks":"JD014600005595042"
> 		}
> 	],
> 	"message":"请求成功",
> 	"result_code":0
> }

### 注意事项:

> 当打单接口返回resultReturnMode = 0 使用







## 6	代理选项表接口

### 请求地址

> 请求地址：{URL}/ getOptions
>
> 请求方式：POST  

### 请求参数

|字段名|类型|长度|校验|说明|
| ------ | ---- | ---- | ---- | ---- |
|coid|String|||物流公司代码 |

### 响应参数

|字段名|类型|长度|校验|说明|
| ------ | ---- | ---- | ---- | ---- |
|tableName|String|||bas_good_type 表示货物类型|
|fieldName|String|||选项显示值|
|fieldNo|String|||选项实际值|

### 请求示例

>  {url}/getOptions

### 响应示例

> {
> 	"body":"[{\"fieldName\":\"1\",\"tableName\":\"bas_test\",\"fieldNo\":\"1\"},{\"fieldName\":\"2\",\"tableName\":\"bas_test\",\"fieldNo\":\"2\"},{\"fieldName\":\"test2_1\",\"tableName\":\"bas_test2\",\"fieldNo\":\"test2_1\"},{\"fieldName\":\"普货\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PH\"},{\"fieldName\":\"PI967\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI967\"},{\"fieldName\":\"PI967-2\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI967-2\"},{\"fieldName\":\"PI966\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI966\"},{\"fieldName\":\"PI969\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI969\"},{\"fieldName\":\"PI970\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI970\"},{\"fieldName\":\"PI970-2\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI970-2\"},{\"fieldName\":\"PI968\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI968\"},{\"fieldName\":\"SPA123\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"SP A123\"},{\"fieldName\":\"PI965\",\"tableName\":\"bas_good_type\",\"fieldNo\":\"PI965\"},{\"fieldName\":\"test1\",\"tableName\":\"bas_test1\",\"fieldNo\":\"test1\"},{\"fieldName\":\"test2\",\"tableName\":\"bas_test1\",\"fieldNo\":\"test2\"}]",
> 	"message":"请求成功",
> 	"result_code":0
> }

## 7其他说明
联邦服务与包装方式对应关系

> FEDEX INTERNATIONAL FIRST
>
>    YOUR_PACKAGING
>
>    FEDEX ENVELOPE
>
>    FEDEX PAK
>
>    FEDEX BOX
>
>    FEDEX TUBE
>
> 
>
> FEDEX INTERNATIONAL PRIORITY
>
>    YOUR_PACKAGING
>
>    FEDEX ENVELOPE
>
>    FEDEX PAK
>
>    FEDEX BOX
>
>    FEDEX TUBE
>
>    FEDEX 10KG BOX
>
>    FEDEX 25KG BOX
>
> FEDEX INTERNATIONAL ECONOMY
>
>    YOUR_PACKAGING
>
>    FEDEX ENVELOPE
>
>    FEDEX PAK
>
>    FEDEX BOX
>
>    FEDEX TUBE
>
> FEDEX INTERNATIONAL PRIORITY FREIGHT
>
> FEDEX INTERNATIONAL ECONOMY FREIGHT
>
>    YOUR_PACKAGING
>
> 


​	
### [UtilsCode/com/ss/utils/checkSCCs.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/CheckSCCs.java)   
* 方法checkSCC  校验社会信用代码    
* checkAab003 校验身份证号  
* getAae053 生成组织机构代码  
* checkNationCode 港澳台证件号规则校验

***

### [UtilsCode/com/ss/utils/StringDateFormat.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/StringDateFormat.java) 
* getStringDateTimeStamp 获取到时间戳精度的时间字符串
* checkSeparator 系统换行

***
### [UtilsCode/com/ss/utils/StringUtils.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/StringUtils.java) 
* to_single_byte 全角转半角字符
* to_mu_type  半角转全角字符
* reverString 反转字符串
* getNumberFromString(String str) 提取字符串中的数字
* charset2UTF8(String str) 转换UTF-8编码
* getRandomString(int len) 获取长度len的随机字符
* contains() 字符A包含字符B?
* string2FileFromBase64Code() Base64 格式字符串转到文件
* toJsonStr(Object src) JSon对象 转成JSon字符串
* json2Collection(String json) JSon字符串转成集合

***
### [UtilsCode/com/ss/utils/SystemProperties.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/SystemProperties.java) 
* javaSystemProperties() 在java代码中获取系统的信息  

***
### [UtilsCode/com/ss/utils/WebSUtil.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/WebSUtil.java) 
* getXMLElementMap() 获取xml中元素的Map集合(元素名重复的会被覆盖)
* execteHttpServer(String soapXml, String url) 调用WebService服务
* getSoapXML(Map<String, Object> data, String SOAPAction) 获取XML报文

***
### [UtilsCode/com/ss/utils/AddSoapHeader.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/AddSoapHeader.java) 
* 在发送消息前，封装Soap Header 信息

***
### [UtilsCode/com/ss/utils/HttpFileUtils.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/HttpFileUtils.java) 
* uploadfile http上传文件
* postFormData() 模拟FORM表单请求
* loadResourceByUrl 下载网络资源
***
### [UtilsCode/com/ss/utils/JSONUtils.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/JSONUtils.java) 

***
### [UtilsCode/com/ss/utils/PropertiesUtil.java](https://github.com/callmess/UtilsCode/blob/master/com/ss/utils/PropertiesUtil.java) 
* getProperty(String key) 读取到配置内容
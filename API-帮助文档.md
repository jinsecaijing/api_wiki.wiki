## 签名规则：
```
签名时的字符一律采用UTF-8编码。
参与加密的参数按照a-z排序，签名MD5必须是小写字母
签名必须参数：
access_key：访问accessKey
date：请求时间戳
sign：签名字段

例如请求参数：
access_key=67086e25c42a89fecfc3d724881c52f6
date=1502280920
last_id=32840

签名添加（请求参数不添加）：
secret_key=71197b858ceaedd3

排序并使用&连接后：
access_key=67086e25c42a89fecfc3d724881c52f6&date=1502280920&last_id=32840&secret_key=71197b858ceaedd3

通过md5获得签名：322993bb8570dd095c5f91e638f07f75
```

## API 列表

#### 文章列表
请求地址：GET `http://api.jinse.com/topic/list`

请求参数：
> last_id : （可选）获取从last_id之后的文章列表

返回参数：
```
[
	{
		id: 32843,   // 文章ID
		url: "http://www.jinse.dev/bitcoin/32843.html",  // 文章地址
		title: "寻找金融新势能 ——2017金融科技夏季峰会",  // 文章标题
		summary: "金融科技是利用技术变革，助力金融业创新发展。",  // 文章摘要
		content: "<p>活动内容：金融科技是利用技术变革</p>",    // 文章内容
		published_at: "2017/6/14 19:43",    // 发表时间
		resource: "金色财经",    // 来源
		resource_url: "",   // 来源地址
		author: "洛比特奇霍",    // 作者
		thumbnail: "http://img.jinse.com/85964_image1.png"  // 文章缩略图
	}
]
```




## PHP Demo
```
<?php
	$accessKey = 'your access key';
	$secretKey = 'your secret key';
	
	$httpParams = array(
		'access_key' => $accessKey,
		'date' => time()
	);
	
	$signParams = array_merge($httpParams, array('secret_key' => $secretKey));
	
	ksort($signParams);
	$signString = http_build_query($signParams);

	$httpParams['sign'] = strtolower(md5($signString));
	
	$url = 'http://api.jinse.com/topic/list?'.http_build_query($httpParams);
	$ch = curl_init();
	curl_setopt($ch, CURLOPT_URL, $url);
	
	$curlRes = curl_exec($ch);
	curl_close($ch);
	
	$json = json_decode($curlRes, true);
	
	var_dump($json);
```
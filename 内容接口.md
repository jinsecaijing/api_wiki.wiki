# 如何获取金色财经内容API ？
#### 1、发邮件至  yanhong@jinse.com   1个工作日回复key
`发送邮件内容如下`
``` 
项目名称：您的项目名称
联系方式：您的 手机号/微信
```
#### 2、根据key，按照下列教程配置即可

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
请求地址：GET `https://api.jinse.com/topic/list`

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


### 快讯列表 （无需签名验证）
请求地址：GET `https://api.jinse.com/live/list`
```
# 国际站地址
美国站：http://www.cointime.com/api/live/list
韩国站：http://kr.cointime.com/api/live/list
日本站：http://jp.cointime.com/api/live/list
俄罗斯：http://ru.cointime.com/api/live/list
新加坡：http://asia.cointime.com/api/live/list
```

请求参数：
> * limit : （可选）获取的条数限制，取值（1-200），默认 20
> * id : （可选）从第几条快讯ID进行查询，默认 0
> * flag : （可选）结合id，是向上（大于）查询还是向下（小于）查询，取值 up、down，默认down

> * 默认值：id=0&flag=down，获取最新的 {limit} 条快讯记录
> * 使用: id=100&flag=down, 获取小于id 100 的 {limit} 条快讯记录，适用于获取历史快讯
> * 使用: id=200&flag=up, 获取大于id 200 的 {limit} 条快讯记录，适用于获取最新快讯（注意，依然会返回小于id为200的数据）


返回参数：
```
{
    news: 20, // 新的快讯数量
    count: 20, // 总的快讯数量
    top_id: 64, // 结果中最新的快讯id
    bottom_id: 45, // 结果中最后的快讯id
    list: [
        {
            date: "2017-11-25", // 快讯按天汇总的日期
            lives: [
                {
                    id: 64,  // 快讯id
                    content: "快讯内容",
                    link_name: "",  // 链接名称
                    link: "",  // 链接地址
                    grade: 4,  // 星级 （5、4、3、2、1、0）
                    highlight_color: "", // 是否标红； red 标红
                    images: [ // 图片地址，分别对应原图地址、缩略图地址和图片大小
                        {
                            url: "http://domain.com/14195.png",
                            thumbnail: "http://domain.com/14195_live.png",
                            height: 100,
                            width: 100
                        },
                        {
                            url: "http://domain.com/14195.png",
                            thumbnail: "http://domain.com/14195_live.png",
                            height: 100,
                            width: 100
                        }
                    ],
                    created_at: 1511614848, // 快讯时间
                    up_counts: 0, // 看涨数量
                    down_counts: 0, // 看跌数量
                    zan_status: null // *忽略
                }
            ]
        }
    ]
}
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
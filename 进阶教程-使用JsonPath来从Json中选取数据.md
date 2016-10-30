#Selector结构
```ruby
public class Selector {
    public String selector, fun, param, path, regex, replacement;
}
```

比起之前的教程，其实Selector还有一个path属性，这个属性就是用来填json path的    
具体的JsonPath使用请参考：[jayway/JsonPath](https://github.com/jayway/JsonPath)    

我在这里只简单介绍一下用法    
先看这个模拟的数据，假设这个是一个网站的API返回的数据：

```javascript
{
    "count": 48,
    "total": 1341,
    "hits": [
        {
            "id": 1399,
            "name": "Pinkerton 2",
            "description": "<p>Adaptation of the manga by Monorino.</p>\n\n<p>Bunch of dudes have had enough of the class monitor in school. She needs to be taught a lesson. \nPreferably with a dick in her mouth. And ass. And pussy.</p>",
            "tags": [
                "school girl",
                "x ray"
            ],
            "brand": "Queen Bee",
            "released_at": "2016-10-13T15:00:00.000Z",
            "views": 76607,
            "favorites_count": 193,
            "created_at": "2016-10-29T16:51:46.000Z",
            "cover_url": "https://static2.hanime.tv/images/covers/pinkerton-2-vVNRF.jpg",
            "hard_subtitle_language": "English",
            "interests": 122089,
            "is_censored": true,
            "is_hard_subtitled": true,
            "poster_url": "https://static3.hanime.tv/images/posters/pinkerton-2-hQEck.jpg",
            "slug": "pinkerton-2",
            "trending_count": 0
        },
        {
            "id": 1398,
            "name": "Fella Hame Lips 1",
            "description": "<p>Based on the manga by Fue.</p>",
            "tags": [
                "vanilla",
                "x ray"
            ],
            "brand": "Edge",
            "released_at": "2016-10-13T15:00:00.000Z",
            "views": 299627,
            "favorites_count": 869,
            "created_at": "2016-10-27T06:22:47.000Z",
            "cover_url": "https://static3.hanime.tv/images/covers/fella-hame-lips-1-xkeNh.jpg",
            "hard_subtitle_language": "English",
            "interests": 426331,
            "is_censored": true,
            "is_hard_subtitled": true,
            "poster_url": "https://static2.hanime.tv/images/posters/fella-hame-lips-1-UOzcI.jpg",
            "slug": "fella-hame-lips-1",
            "trending_count": 0
        }
    ]
}
```

这里是要取到对应数据应该写的规则：    
```javascript
    {
        "indexRule": {
            "category": {
                "path": "$",
                "regex": "\"views\":(\\d+).*?\"favorites_count\":(\\d+)",
                "replacement": "✦$1    ❤$2"
            },
            "cover": {
                "path": "$.cover_url",
                "regex": "(http[^\"]*?\\.(?:jpg|jpeg|png|gif|bmp))"
            },
            "datetime": {
                "path": "$.created_at"
            },
            "description": {
                "path": "$.description"
            },
            "idCode": {
                "path": "$.slug"
            },
            "item": {
                "path": "$.hits"
            },
            "tags": {
                "path": "$.tags"
            },
            "title": {
                "path": "$.name"
            },
            "uploader": {
                "path": "$.brand"
            }
        }
    }
```

我把无关紧要的部分删掉了，只留下了indexRule    
可以看到item的path是"$.hits"，因为item应该选中的是一个对象数组    
而和解析html时一样，其他的Selector都是基于item选出来的数组中的每一个元素的    
例如title的path是"$.name"，即是取hits数组中的每个item的name属性作为标题   

需要注意的是，如果json path取到的属性是数字或者字符串，得到的结果就是这个字符串，但是如果取的是一个json对象，例如category的path是"$"，取的是当前item本身，则取到的是这个对象的完整json字符串，所以category里使用正则表达式来从整个json字符串中取出有用的数据

最后，提一下其实并不一定需要网址返回的数据是纯粹的JSON才能使用json path，比如说如果网页的html中script内有所有item的json，你也可以使用item的正则表达式把这段json提取出来，然后填写path取出其中的item部分的数组，例如：
```javascript

            "item": {
                "selector": "script",
                "fun": "html",
                "path": "$",
                "regex": "app\.page\[\"pins\"\].*?(\[\{.*?\}\]);"
            }
```

其中首先通过selector选出script（多个），然后通过regex进行匹配，匹配不到的会被排除，直到找到一个能匹配到的script，将其中app.page["pins"]后面的那部分json提取出来    
之后完全跟上面一样的用法，先通过item的path取出数组，这里可能解析出的json本身就是个数组，所以直接用$代表取本身   
#####代码
```
var cookieProperties = [HTTPCookiePropertyKey: String]()
            cookieProperties[HTTPCookiePropertyKey.name] = "key" as String
            cookieProperties[HTTPCookiePropertyKey.value] = "value" as String
            cookieProperties[HTTPCookiePropertyKey.domain] = "http://xxxx.com" as String
            cookieProperties[HTTPCookiePropertyKey.path] = "/" as String
            
            let cookie = HTTPCookie(properties: cookieProperties)
            HTTPCookieStorage.shared.setCookie(cookie!)
```
#####发现输出时有值
```
let cookieArray = HTTPCookieStorage.shared.cookies!
            for cookie in cookieArray
            {
                print("name:\(cookie.name),value:\(cookie.value)")
            }
```
>name:JSESSIONID,value:A695DD783ACCA2355AF7B9005AF4B3A5
name:key,value:value


#####但是抓包时没有自己设置的cookie

![image.png](http://upload-images.jianshu.io/upload_images/1605521-39a8dd1dc8913c5a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#####这是因为 HTTPCookiePropertyKey.domain 值设置的不对,应该如下设置：
`  cookieProperties[HTTPCookiePropertyKey.domain] = "xxxx.com" as String  `

![image.png](http://upload-images.jianshu.io/upload_images/1605521-c078525fdfa516fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


#####问过安卓哥哥那边，他们带了http没问题。应该就是规范不一样吧。
###记一坑。
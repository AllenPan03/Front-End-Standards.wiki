## 前端 (HTML CSS JS) 多语言解决方案

### JS交互文案多语言 (非AJAX，无服务器请求)
*注：以下属性均大小写敏感*

#### 供JS取得当前语言方案， 
 
##### 1. 设置最外层 `HTML` 标签的`lang`属性，如：`zh`，`zh`，`en`   
参考：[HTML5 lang](http://www.w3school.com.cn/tags/html_ref_language_codes.asp)
```html
<html lang="zh">
…
</html>
```
##### 2. 添加 `<body>` `Class` 属性，如：`zh-CN`，`zh-TW`，`en-US`  
```html
<html lang="zh">
<head></head>
<body class="xxx yyy zh-CN">
</html>
```
##### 3. 给 HTTP Header 返回状态添加 `Accept-Language` 字段：
参考：[HTTP Header](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.4)

`Accept-Language: en`

##### 4. 设置`语言字段`的浏览器`Cookie`

----

### JS 多语言流程

    --- js/
     |---- /en-US.js                英文语言包  
     |---- /zh-CN.js                中文简体语言包             
     |---- /zh-TW.js                中文繁体语言包

`en-US.js`文件结构：

```js
var $lang = {
    "用户名" : "User Name",
    "此处用户名不能为空" : "Login can't be blank here"
};
```
`zh-TW.js`文件结构：

```js
var $lang = {
    "用户名" : "用戶名",
    "此处用户名不能为空" : "此處用戶名不能為空"
};
```
JS中调用方式：

```js
$lang["用户名"]
$lang["此处用户名不能为空"]
```

### CSS 多语言流程
注：css中的多语言体现在，图片（如：按钮文字，Banner文字等），才用CSS优先级覆盖的原理，根据当前语言设置调取最佳的CSS文件。

    --- css/
     |---- /style.css                        主样式表 
     |---- /images/sprite.png                默认图片(简体) 
     ...     
     |---- /images/en-US/sprite.png          英文图片 
     ...
     |---- /images/zh-TW/sprite.png          繁体中文图片

#### 主`style.css` 中 `background-image` 写法：（使用优先级覆盖的逻辑）

```css
body .icon{ background-img:url("images/sprite.png"); }
body.en-US .icon{ background-img:url("images/en-US/sprite.png"); }
```

### HTML 中的多语言图片，由`PHP`控制输出
```html
<img src="../logo.png"/>
<img src="../logo-tw.png"/>
<img src="../logo-en.png"/>
```
GetCookies
SuperManito edited this page 3 days ago · 14 revisions
请认真阅读下面的教程
1. 电脑Chrome系浏览器打开京东移动端官网https://m.jd.com/
 注：建议使用无痕窗口，因为当需要切换账号时，一旦手动注销当前账号就会导致之前获得的cookie失效，该项目最多可以同时使用6个账号。

2. 在浏览器中按F12进入开发者模式面板，然后点下图中的图标。
 注：不同Chrome系浏览器操作类似，例如最新的Edge Chromium版。

3. 此时是未登录状态，请使用手机短信验证码方式登录，如已登录请忽略此步骤。
注：建议使用手机短信验证码登录，此方式cookie有效时长大概为31天，相较于其它登录方式时效最长。

4. 登录后，选择开发者模式面板中的Network，有很多链接点击箭头3这里清空下。


5. 然后回到左边的京东页面点击底部导航栏我的，这样出来的链接就变少了，如果没有就刷新网页多试几次。


6. 在开发者模式面板中点击链接log.gif，右边滚动条向下滑找到cookie:，复制完整内容到本地，下面需要用到。


7. 在开发者模式面板的Console中输入以下三行内容。
var CV = '';
var CookieValue = CV.match(/pt_key=.+?;/) + CV.match(/pt_pin=.+?;/);
copy(CookieValue);


8. 将从第⑹步Network中复制出来的Cookie填入下面第一行的’单引号’内，如图，然后执行。


9. 成功回车执行后，我们想要的内容就会在你的系统剪贴板上，然后右键粘贴或Ctrl + V至本地，下面需要用到。
注：内容格式为”pt_key=xxxxxxx;pt_pin=xxxxx;”，有如下俩种情况，不排除其它可能性，京东账号注册方式不同呈现的内容也不同，每个账号都不一样，内容是否正确需通过脚本进行验证，以下内容仅供参考。

pt_key=AAakjshdsaZHQOd_SiYLYi8shkjsahkdjsahdskjahdsakho;pt_pin=jd_6a596373acc;
pt_key=Aadq7wmHADCwQ831254235VA5J7mh3_b-czTdFNIyXtRN1WasfewqqawZItEp1dQhjgfnrmrc;pt_pin=%E7%AB%A2%E9%AB%A1%E5%13%78;

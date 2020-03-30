
注意，使用 -k/--insecure ，是不对服务器的证书进行检查，这样就不必关心服务器证书的导出问题了。

windows环境下 curl 安装和使用

当git clone 时提示 time out ，那可能是没有网络访问，需要设置代理 ：
git config --global https.proxy "http://工号:密码@proxy.huawei.com:8080"
git config --global http.proxy "http://工号:密码@proxy.huawei.com:8080"


windows设置临时环境变量path
所有在命令行下对环境变量的修改只对当前窗口有效，不是永久性的修改。
1.查看当前所有可以的环境变量：
输入 set

2.查看某个环境变量：输入
set 变量名　
set path

3.修改环境变量：输入
set 变量名=变量内容：
set path=d:\test

4.追加环境变量内容: (分号分隔)
set 变量名=%变量名%;变量内容
set path=%path%;d:\file
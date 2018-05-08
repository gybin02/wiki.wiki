1.手机端使用条件；
- 手机电脑，同一网络；
- SSL的URL，需要安装 证书， 然后在 SSL Proxying  Setting里面加上域名；

2. 电脑使用
- 开启 MacOS Proxy 
- 开启 Proxy Setting - MacOS enable，， 可以用来，查看 Android Studio 下的Library；

3. Chrome使用

- 开启 MacOS Proxy
- 开启，Proxy Setting - MacOS enable。 如果还是没有响应，可以先关掉选项，然后在试；


#### 开启HTTPS 抓包
1.访问： chls.pro/ssl 下载证书。 或者 Charles 里面 Save  pem证书，再导入到SD卡从SD卡安装
2. Charles 开启 enable ssl Proxy. 配置SSL 域名：
```
true	*.seeyouyima.com
```
3. 杀掉要抓包应用重启。
使用方法：
在__main__.py文件中编写代码
1.将你的数据库配置为account（账号），username（用户名），password（密码），bp（金币），fenghao（状态），email（邮箱）
2.在__main__.py中的host字段加入自己的mysql服务器主机名（IP地址也可以）port=链接数据库的端口,user=（链接数据库的用户名）,password='（链接数据库密码）',database（连接的数据库名）
3.在__main__.py：把下列代码：
155 #server = pywsgi.WSGIServer(('0.0.0.0',0),app)
156 #server.serve_forever()
改为：
155 server = pywsgi.WSGIServer(('你的服务器IP地址',访问端口),app)
156 server.serve_forever()

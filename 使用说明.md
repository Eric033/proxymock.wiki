# 场景1：超时异常模拟1--timeout
```mermaid
graph LR
    Client --> ProxyMock;
    ProxyMock -.丢弃.-> Server;
```
```
method：post
API：/createNewRules
Body: {
		"ty":"add",
		"data":
			{"orCondition":[
					 {"andCondition":[{"xpath":"//name","operator":"eq","value":"eric"}]}
			 ],
			 "actions":[
					 {"mode":"timeout","templateName":"60"}
			 ],
			 "expiresec":3600
			}
	}

实例命令：
curl 127.0.0.1:9091/createNewRules -X POST -d '{"ty":"add","data":{"orCondition":[ {"andCondition":[{"xpath":"//name","operator":"eq","value":"eric"}]} ], "actions":[  {"mode":"timeout","templateName":"5"} ], "expiresec":3600}}'
```
 > 超时时间单位 秒
 > 超时时间字段名称与模板文件字段共用
# 场景2：超时异常模拟2--timeout
```mermaid
graph LR
    Client --> ProxyMock;
    ProxyMock --> Server;
    ProxyMock -.丢弃.-> Client;
    Server --> ProxyMock;
```
```
method：post
API：/createNewRules
Body: 	{
		"ty":"add",
		"data":
			{"orCondition":[
					 {"andCondition":[{"xpath":"//name
","operator":"eq","value":"elva"}]}
			 ],
			 "actions":[
					 {"mode":"forward","Forward":"127.0.0.1:8808"},
					 {"mode":"timeout","templateName":"60"}
			 ],
			 "expiresec":3600
			}
		
	}

实例命令：
curl 127.0.0.1:9091/createNewRules -X POST -d '{"ty":"add","data":{"orCondition":[ {"andCondition":[{"xpath":"//TRAN_DATE","operator":"eq","value":"20281221"}]} ], "actions":[ {"mode":"forward","Forward":"127.0.0.1:8808"}, {"mode":"timeout","templateName":"5"} ], "expiresec":3600}}'
```
 > action 字段包括一个以上的动作，匹配后按顺序执行，该例子会先执行forward再执行timeout

 > 转发地址格式为 ip:port ，请不要添加前缀否则会导致转发规则报错失效，如http://10.10.10.1:8080
# 场景3：修改请求报文--pre
```mermaid
graph LR
    Client --> ProxyMock;
    ProxyMock --修改--> Server;
    ProxyMock --> Client;
    Server --> ProxyMock;
```
```
method：post
API：/createNewRules
Body: 	{
		"ty":"add",
		"data":
			{"orCondition":[
					 {"andCondition":[{"xpath":"//name[2]","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]}
			 ],
			 "actions":[
			           {"mode":"pre","items":[{"xpath":"//name[2]","operator":"set","value":"eric"},{"xpath":"//age","operator":"set","value":"6"}
					 
					]},
					{"mode":"forward","Forward":"127.0.0.1:8808"}
			 ]
			}
		
	}

实例命令：
curl 127.0.0.1:9091/createNewRules -X POST  -d '{"ty":"add","data":{"orCondition":[ {"andCondition":[{"xpath":"//name[2]","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]} ], "actions":[           {"mode":"pre","items":[{"xpath":"//name[2]","operator":"set","value":"eric"},{"xpath":"//age","operator":"set","value":"6"} ]},{"mode":"forward","Forward":"127.0.0.1:8808"} ]}}'
```
# 场景4：修改转发后的应答报文--post
```mermaid
graph LR
    Client --> ProxyMock;
    ProxyMock --> Server;
    ProxyMock --修改--> Client;
    Server --> ProxyMock;
```
```
method：post
API：/createNewRules
Body: 	{
		"ty":"add",
		"data":
			{"orCondition":[
					 {"andCondition":[{"xpath":"//name","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]}
			 ],
			 "actions":[
					 {"mode":"forward","Forward":"127.0.0.1:8808"},
					 {"mode":"post","items":[{"xpath":"//name","operator":"set","value":"elva"},{"xpath":"//age","operator":"set","value":"6"}]}
			 ]
			}
		
	}

实例命令：
curl 127.0.0.1:9091/createNewRules -X POST  -d '{"ty":"add","data":{"orCondition":[ {"andCondition":[{"xpath":"//name","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]} ], "actions":[ {"mode":"forward","Forward":"127.0.0.1:8808"}, {"mode":"post","items":[{"xpath":"//name","operator":"set","value":"elva"},{"xpath":"//age","operator":"set","value":"6"}]} ]}}'
```
# 场景5：挡板--mock
```mermaid
graph LR
    Client --> ProxyMock;
    ProxyMock --返回模板并修改--> Client;
```

```
步骤1：上传挡板
method：post
API：/createNewTemplate
Body: 	{
		"ty":"add",
		"templateName":"1234",
		"data":"<testsuites><testsuite><testcase>positive</testcase><testcase>nagtive</testcase></testsuite></testsuites>"
	}

实例命令：
curl 127.0.0.1:9091/createNewTemplate -X POST  -d '{"ty":"add","templateName":"1234","data":"<testsuites><testsuite><testcase>positive</testcase><testcase>nagtive</testcase></testsuite></testsuites>"}'

步骤2：挡板逻辑添加
method：post
API：/createNewRules
Body: 	{
		"ty":"add",
		"data":
			{"orCondition":[
					 {"andCondition":[{"xpath":"//name","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]}
			 ],
			 "actions":[
					 {"mode":"forward","Forward":"127.0.0.1:8808"},
					 {"mode":"post","items":[{"xpath":"//name","operator":"set","value":"elva"},{"xpath":"//age","operator":"set","value":"6"}]}
			 ]
			}
		
	}

实例命令：
curl 127.0.0.1:9091/createNewRules -X POST  -d '{"ty":"add","data":{"orCondition":[ {"andCondition":[{"xpath":"//name","operator":"eq","value":"MM"},{"xpath":"//age","operator":"eq","value":"4"}]} ], "actions":[ {"mode":"mock","templateName":"1234"},{"mode":"post","items":[{"xpath":"//testcase[2]","operator":"set","value":"6"},{"xpath":"//testcase[1]","operator":"Correlate","value":"//name"}]}]} }'
```
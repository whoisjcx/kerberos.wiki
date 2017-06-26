Welcome to the kerberos wiki!
设计文档

1.整体框架
	开发环境：
设备：物理机4台，虚拟机若干。
开发语言：JAVA
源代码管理：github

验证系统整体分为四个部分，分别为AS，TGS，Client，Server。
	
	流程图：









时序图：



2.详细设计
	2.1数据包
		数据包格式
0  数据包种类      3	4         数据段                              end


	


数据包分为八种：
0000：C->AS	
0001：AS->C
0010：C->TGS
0011：TGS->C
0100：C->S（请求认证）
0101：S->C（双向认证）
0110：C->S（请求服务）
0111：S->C（提供服务）




具体内容：
0000：C->AS
0  种类   3	4  IDc     11                            	12     IDtgs      19	20    TS1        end



0001：AS->C
0  种类   3	4    Ekc[Kc,tgs||IDtgs||TS2||LIFETIME2||TICKETtgs]     end                    



明文格式：

0 Kc,tgs  63	64 IDtgs 71	72 TS2 103	104 LIFETIME2 135	136 TICKET end

TICKET = Ektgs[Kc,tgs||IDc||ADc||IDtgs||TS2||LIFETIME2]
TICKET明文格式：

0 Kc,tgs  63	64 IDc 71	72 ADc 103	104 IDtgs 111	112 LIFETIME2   end

0010：C->TGS
0 种类 3	4 IDv 11	12 TICKETtgs 139	140      AUTHENTICATOR      end



TICKET = Ektgs[IDc||ADc||IDtgs||TS1||LIFETIME1]
TICKET明文格式：

0 IDc  7	8 ADc 39	40 IDtgs 47	48 TS1 79	80    LIFETIME1        end

AUTHENTICATOR = Ekc,tgs[IDc||ADc||TS3]
AUTHENTICATOR明文格式：
0  IDc  7	8    ADc   39   	40                TS3                   end



0011：TGS->C
0 种类  3	4       Ekc,tgs[Kc,v||IDv||TS4||TICKETv]                 end



明文格式：

0 Kc,v 63	64 IDv 71	72 TS4 103	104    TICKETv                    end

TICKETv = EKv[Kc,v||IDc||ADc||IDv||TS4||LIFETIME4]
TICKET明文格式：

0 Kc,v 63	64 ADc 39	40 IDv 47	48   TS4   79	80    LIFETIME1    end

0100：C->V（请求认证）
0 种类   3	4       TICKETv          195	196     AUTHENTICATORc   end



0101：V->C（双向认证）
0  种类  3	4               TS5+1                                   end



0110：C->V（请求服务）
0  种类  3	4               数据段                                  end



0111：V->C（提供服务）
0  种类  3	4               数据段                                  end




	2.2 类设计（函数标明传入传出参数）
		DES类：
Class Des{
Int Password;
// 传入八位密钥更改Passord
Void setPassword(String str);

String getPassword(String)
{
Return Password;
}
// 明文加密 传入明文，返回密文
String getSecret(String str)

// 密文转明文 传入密文，返回明文
String getClear(String str)
	}
			
		AS类：				
	Class AS{

				string ID	//ID号
				string IP	//IP地址
				int port	//监听端口
				string IDtgs	//tgs的ID
				int TS
				ListenThread	//监听线程
				SendThread		//发送线程
				String Ktgs	AS和TGS的对称钥
				数据包类
				Serversocket
				Socket
				//数据库连接相关类
				void ConnSql()	//连接数据库
				string getKey(string IDc)	//查IDc的对称钥
				string newKey()	//生成新的sessionkey
				int getTS()		//得到当前时钟
				bool isLegal(数据包类)	//检查当前收到数据包是否合法
				@Override ListenThread.run()	//监听线程
				@Override SendThread.run()		//发送线程
}
				
逻辑图：





数据库表设计：
AS表：
IDc	IPc	Key
		
		



		TGS类			
			Class TGS{
				string ID
				string IP
				int port
				int TS
				string Ktgs	//AS和TGS的会话密钥
				ListenThread
				SendThread
				//数据包类
				Serversocket
				Socket
				//数据库连接相关类

				//成员函数：
				void ConnSql()	//连接数据库
				string getKey(string IDv)	//查IDv的对称钥
string newKey()	//生成新的sessionkey
				int getTS()		//得到当前时钟
				bool isLegal(数据包类)	//检查当前收到数据包是否合法
				@Override ListenThread.run()	//监听线程
				@Override SendThread.run()		//发送线程
}

		逻辑图：与AS类似

		数据库表
		TGS表：
IDv	IPv	Key
		
		



		Client类：
Class Client{
Private String willsend;  // 将要发送的内容，封装成数据包后再发送
Void setwillsend();
String getwillsend();
Private Int port;   // 监听的端口号
Void setport();
String getport();
Private InetAddress Address;   // 客户端的ip地址
Void setAddress();
String getAddress();
// 目的地址的ip和端口号
Private Int PointPort;
Private InetAddress PointAddress;
Void setPointPort();
Void setPoint Address();

//进行数据包种类为0000的发送操作，传入要进行封装的数据段str；
Void CtoAS_0000(string str);

//进行数据包种类为0010的发送操作，传入要进行封装的数据段str；
Void CtoTGS_0010(string str);

//监听端口号为p的端口,收到消息后进行解包，并根据解包后的内容进行下一步操作
Void startmonitor(int P);

//在监听到数据包围0001的AS->C操作后执行下面这个方法。
Void Do_0100_ASC();

//在监听到数据包围0011的TGS->C操作后执行下面这个方法。
Void Do_0011_TGSC();

//在监听到数据包围0101的S->C操作后执行下面这个方法。
Void Do_0101_SC();

//在监听到数据包围0111的S->C操作后执行下面这个方法。
Void Do_0111_SC();
}

逻辑图：

		Server类：
Class Server{
Private String willsend;  // 将要发送的内容，封装成数据包后再发送
Void setwillsend();
String getwillsend();
Private Int port;   // 监听的端口号
Void setport();
String getport();
Private InetAddress Address;   // 服务器的ip地址
Void setAddress();
String getAddress();
// 目的地址的ip和端口号
Private Int PointPort;
Private InetAddress PointAddress;
Void setPointPort();
Void setPoint Address();
//进行数据包种类为0101的发送操作，传入要进行封装的数据段str；
Void StoC_0101(string str);
//进行数据包种类为0111的发送操作，传入要进行封装的数据段str；
Void StoC_0111(string str);
//监听端口号为p的端口,收到消息后进行解包，并根据解包后的内容进行下一步操作
Void startmonitor(int P);
//在监听到数据包围0100的C->S操作后执行下面这个方法。
Void Do_0100_CS();
//在监听到数据包围0110的C->S操作后执行下面这个方法。
Void Do_0110_CS();
}

			逻辑图：
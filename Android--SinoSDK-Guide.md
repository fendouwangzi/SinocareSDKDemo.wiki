# 1. SinoSDK说明
SinoSDK 是三诺生物传感股份有限公司的蓝牙血糖仪连接的SDK。

## 1.1 文件说明

SinoSDK 主要是通过SinoSDK.framework方式进行集成。

## 1.2 手机设备的Android系统版本和蓝牙版本要求
安稳+air版，需要SinoSDK 支持android 4.3及以上操作系统，支持蓝牙4.0，支持ble
蓝牙WL-1血糖仪（微信版）,需要SinoSDK 支持android 4.0及以上操作系统，支持蓝牙3.0
蓝牙WL-1血糖仪（直连版），需要SinoSDK 支持android 4.0及以上操作系统，支持蓝牙3.0

# 2. 集成方法

# 3.接口说明

# 4. 血糖仪的错误码和状态码
## 4.1 与Sinocare设备通讯状态的枚举
	public final static int SC_BLOOD_FFLASH = 0x01;//滴血闪烁(提示请插入试条测试)
	public final static int SC_MC_TESTING = 0x02;//仪器正在测试
	public final static int SC_MC_SEND_SUCCESS= 0x03;
	public final static int SC_MC_SHUTTINGDOWN = 0x04;//仪器正在关闭
	public final static int SC_MC_SHUTDOWN = 0x05;//仪器已关机

## 4.2 蓝牙状态发生改变的枚举
	public final static int SC_MC_BLUETOOTH_CONNECTING = 0x06;//蓝牙正在连接中
	public final static int SC_MC_BLUETOOTH_CONNECT_FAILURE = 0x07;//蓝牙连接失败
	public final static int SC_MC_BLUETOOTH_DISCONNECTED = 0x08;//蓝牙连接断开连接

## 4.3 SinoSDK错误码
	public final static int  SC_LOW_POWER = 0x01;//E-1 电力不足
	public final static int  SC_OVER_RANGED_TEMPERATURE = 0x02;//E-2 超过仪器测试温度范围
	public final static int  SC_ERROR_OPERATE = 0x03;//E-3 错误操作
	public final static int  SC_ERROR_FACTORY = 0x06;//E-6 出厂设置错误
	public final static int SC_ABLOVE_MAX_VALUE = 0x11;//HI 高于33.3 mmol/L
	public final static int SC_BELOW_LEAST_VALUE = 0x12;//LO 低于1.1
	public final static int SC_AUTH_ERROR = 0x10;//鉴权失败
	public final static int SC_BLUETOOTH_PAIR_ERROR = 0x11;//配对失败
	public final static int SC_UNDEFINED_ERROR = 0xFF;//未知错误


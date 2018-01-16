
	当前类型范围 0~65535
	分为8个段，其他枚举值为保留值
	当前只用到4个段,分别是 事件,通知,报警,实时
	
### 用于推送时的类型数据结构
	{
		type: 类型值1024/5003,
		param:{
			//类型对应的参数
		},
		timestamp: 建立时间(unix timestamp)
	}
	
### 类型区间定义

枚举值区间 | 类型 | 前缀 
:----:|------|:---------:
1~1024 |<font color="#228B22">保留</font> |
1025~2048|实时|RT
2049~3072|<font color="#228B22">保留</font>|
3073~4096|报警|   ALT
4097~5120|<font color="#228B22">保留</font>|
5121~6144|通知|   NTF
6145~7168|<font color="#228B22">保留</font>|
7169~8192|事件|   EVT

### 类型详情以及约定参数

类型键 | 类型值 | 说明 |  参数
:----|------|:------------|:------
RT_AUTOCONTROL|500|自动控制|详见描述
RT_RECHARGING|501|充值|详见描述
RT_TENEMENTBILL|502|租户计费|详见描述
NTF_CONTROLAUTH|5100|控制验证码|uid: 用户ID, deviceid: 仪表ID, devicetitle: 仪表名称, authcode: 校验码, expires: 有效期
NTF_BALANCEINSUFFICIENT|5300|余额不足|uid: 用户ID, username: 用户名, time: 时间, balance: 余额, project: 项目ID, projecttitle: 项目名称
NTF_ACCOUNTARREARS|5301|账户欠费|uid: 用户ID, username: 用户名, time: 时间, balance: 欠费金额, project: 项目ID, projectname: 项目名
NTF_ARREARSSTOPSERVICES|5303|欠费停止服务|uid: 用户ID, username: 用户名, time: 时间, balance: 余额, project: 项目ID, projectname: 项目名
NTF_ACCOUNTNEW|5305|账户开通|uid: 用户ID, passwd: 用户密码, username: 用户名, project:项目ID, projectname: 项目名
NTF_WITHDRAW|5306|提现支出|uid: 财务用户ID, amount: 提现金额, handlingcharge: 手续费, origin: 提现渠道名, time: 时间, project: 项目ID, orderno: 订单ID, projectname: 项目名
NTF_RECHARGING|5307|充值成功|uid: 商户ID, username: 用户名, amount: 充值额, balance: 余额, project: 项目ID,orderno: 订单ID, projectname: 项目名
NTF_APPUPGRADE|5308|APP升级|info: 升级维护信息
NTF_PLTUPGRADE|5309|平台升级维护|info: 升级维护信息
NTF_REMINDRECHARGE|5310|催缴费用|uid: 商户ID, username: 用户名, balance: 余额, project: 项目ID, projectname: 项目名
NTF_RENTBILL|5400|房租账单|userId:用户Id,amount:账单金额,projectId: 项目Id
NTF_BILLEXPIRED|5401|账单过期|userId:用户Id,amount:账单金额,projectId: 项目Id
EVT_CONTROLSEND|7200|发送命令|session:命令组id
EVT_CONTROLDONE|7201|命令完成|cmdid:命令id,code:状态,response:返回值
EVT_DEVICESYNC|7203|设备同步|详见描述

### 描述

#### 租户计费 RT_SHOPBILLING

    {
        tid: 商铺ID,
        projectid: 项目ID,
        cash: 金额
        balance: 余额
    }
#### 充值 RT_RECHARGING

    {
        tid: 商铺ID,
        uid: 用户ID,
        projectid: 项目ID,
        cash: 金额
        balance: 余额
    }

#### 设备同步

    {
      buildingid: 建筑ID/区域码
      gatewayid: 网关ID,
      commands:[
        {
          addrid: 设备地址,
          command: 命令,
          driver: 驱动,
          ext: 扩展属性,
          id: 事件id,
          meterid: 仪表偏移,
          param: 命令参数
        }
      ]
    }
目前APP所以接口都有验证功能，如果设备没有注册，会返回：Not register。
如果插入的不是绑定sim卡，会返回：Sim error
正确则会返回正确的数据。

状态信息表gz-datas：两个SOS号码（12位）和GPS开关（1位）

GPS位置信息表gps-collections：
device_id,latitude,longitude,acc,cell_id,lac,plmn,created time

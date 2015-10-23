目前APP所以接口都有验证功能，如果设备没有注册，会返回：Not register。
如果插入的不是绑定sim卡，会返回：Sim error
正确则会返回正确的数据。

状态信息表 gz-datas：两个SOS号码（12位）和GPS开关（1位）

GPS位置信息表 gps-collections：
* device_id - 设备号
* orientation - 电量
* battery - 电量
* latitude - 经度
* longitude - 纬度
* acc - 定位的精准度单位米
* cell_id - 蜂窝小区ID的位置 (基站数据Part 1)
* lac - 位置区码 (基站数据Part 2)
* plmn - 移动公司的识别码，比如在我们中国，46000是中国移动，46001是中国电信
* imsi - sim卡的移动识别码，全球唯一的
* created_time - 发送时间
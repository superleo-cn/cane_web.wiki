<table>
    <tr>
        <td colspan="2">APP查询GPS信息（一条，最新）- /fw/public/api/gps-collections/last_record/1/devid_filter/${device_id}?ak=${token} - GET </td>
    </tr>
    <tr>
        <td colspan="2">获取GPS的最新信息,返回最近一条。
  </td>
    </tr>
    <tr>
        <td colspan="2">输入参数</td>
    </tr>
    <tr>
        <td>参数</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>device_id</td>
        <td>提交的手杖设备号</td>
    </tr>
    <tr>
        <td>ak</td>
        <td>token的值</td>
    </tr>
    <tr>
        <td colspan="2">输出参数</td>
    </tr>
	<tr>
        <td>返回示例代码</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>
<pre>
{
    "status":{
        "code":100001,
        "message":"denied"
    },
    "data":null
}
</pre></td>
        <td>Token 错误。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "status":"Not register"
}
</pre></td>
        <td>未注册。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "status":"Sim error"
}
</pre></td>
        <td>SIM卡改变。(注意: 之前有区分锁卡和不锁卡, 该返回值已弃用)</td>
    </tr>
    <tr>
        <td>
<pre>
{
    "status":{
        "code":30061,
        "message":"Success"
    },
    "data":{
        "latitude":"22.568438042535",
        "longitude":"113.86681532118",
        "flag":"1",
        "acc":"1329",
        "created":"2015-03-24 15:19:19",
        "orientation":"5"
    },
    "pageCount":0
}
</pre></td>
        <td>只要data不为空，即表示成功。</td>
    </tr>
</table>

相关参数说明：

* flag - 0为GPS信息，1为基站信息。
* pageCount - 分页得到的总数，分页大小在后台自己配置
* Device_to_sim 表 - 是联通导入表，需要先建立此表，然后才可以操作其他。
* Gz_stauts 表 - 是拐杖状态表
* Gpa_collection 表 - 是位置坐标表
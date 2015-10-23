<table>
    <tr>
        <td colspan="2">设置常用联系人和sos号码 - /fw/public/gz-datas/setContacts?ak=${token} - POST</td>
    </tr>
    <tr>
        <td colspan="2">设置常用联系人和sos号码。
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
        <td>Token的值</td>
    </tr>
    <tr>
        <td>sos_one</td>
        <td>1号sos号码</td>
    </tr>
    <tr>
        <td>sos_two</td>
        <td>2号sos号码</td>
    </tr>
    <tr>
        <td>phone_num</td>
        <td>联系人列表(phone_num=张三：12369,李四：96312,王五：96310)</td>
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
        "code":20061,
        "message":"Success"
    },
    "data":{
        "100":{
            "latitude":"22.571367",
            "longitude":"113.861725",
            "created":"2015-03-24 11:17:21",
            "orientation":"2",
            "acc":"7.000000",
            "flag":0,
            "cell_id":"21153",
            "lac":"9529"
        },
        "101":{
            "latitude":"22.571362",
            "longitude":"113.862228",
            "created":"2015-03-24 11:11:23",
            "orientation":"2",
            "acc":"7.600000",
            "flag":0,
            "cell_id":"21153",
            "lac":"9529"
        },
        "102":{
            "latitude":"22.571573",
            "longitude":"113.862427",
            "created":"2015-03-24 11:05:18",
            "orientation":"2",
            "acc":"8.800000",
            "flag":0,
            "cell_id":"21153",
            "lac":"9529"
        }
    },
    "pageCount":199
}
</pre></td>
        <td>成功信息</td>
    </tr>
</table>

相关参数说明：

* flag - 0为GPS信息，1为基站信息。
* pageCount - 分页得到的总数，分页大小在后台自己配置
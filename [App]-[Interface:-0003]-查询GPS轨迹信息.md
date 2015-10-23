<table>
    <tr>
        <td colspan="2">查询状态信息接口 - /fw/public/gps-collections/devid_filter/${device_id}/time/${timestamp}- GET </td>
    </tr>
    <tr>
        <td colspan="2">has_new_data 为1时说明没有同步成功，为0时候说明同步成功，当程序退出时也同步消息，如不成功，则下次心跳再同步。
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
        <td>time</td>
        <td>请求时间 (long类型，精确到yyyyMMddHHmmss)</td>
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


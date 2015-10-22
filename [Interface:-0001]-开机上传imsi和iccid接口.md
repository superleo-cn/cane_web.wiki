<table>
    <tr>
        <td colspan="2">手杖开机上传imsi和iccid接口 - /fw/public/api/gz-data-apis/firstUpload - POST</td>
    </tr>
    <tr>
        <td colspan="2">手杖开机上传接口，包括第一次开机激活的数据上传。</td>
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
        <td>imsi</td>
        <td>移动识别标识</td>
    </tr>
    <tr>
        <td>iccid</td>
        <td>SIM卡的识别标识</td>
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
    "sign":"imsiback",
    "status":"Success",
    "time_init": "2015-07-17 14:59:23",
    "data":{  
        "sos_one":"111",
        "sos_two":"222",
        "gps_switch":1
    }
}
</pre></td>
        <td>第一次开机, 返回的数据。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "sign":"imsiback",
    "status":"Success",
    "time_init": "2015-07-17 14:59:23"
}
</pre>
        </td>
        <td>以后每次开机，返回的数据。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "sign":"imsiback",
    "status":"Illegal"
}
</pre>
        </td>
        <td>发送失败，设备号不存在。</td>
    </tr>
    </tr>
</table>

相关参数说明：

* gps_switch - 控制手杖是否上报定位信息
* sos_one - 1号联系人
* sos_two - 2号联系人
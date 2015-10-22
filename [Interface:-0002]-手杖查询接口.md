<table>
    <tr>
        <td colspan="2">手杖开机上传imsi和iccid接口 - /fw/public/api/gz-data-apis/getStatus - POST</td>
    </tr>
    <tr>
        <td colspan="2">手杖查询接口，查询当前手杖的相关设置信息。</td>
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
    "sign":"hrt_no",
    "status":"No"
}
</pre></td>
        <td>没有最新的数据。</td>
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
        <td>发送成功。</td>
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
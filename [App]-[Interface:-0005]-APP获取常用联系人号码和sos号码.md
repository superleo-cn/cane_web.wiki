<table>
    <tr>
        <td colspan="2">获取常用联系人号码和sos号码 - /fw/public/gz-datas/getContacts?ak=${token} - POST</td>
    </tr>
    <tr>
        <td colspan="2">通过Token获取常用联系人号码和sos号码。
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
        <td>token的数值</td>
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
    "status":"Empty"
}
</pre>
        </td>
        <td>参数为空。</td>
    </tr>
    <tr>
        <td>
<pre>
{
    "status":"Success",
    "sos_phone":{
        "sos_one":"18570616136",
        "sos_two":"13128988634"
    },
    "phone_num":[
        {
            "phone":"13128988634",
            "name":"\u5c0f\u718a"
        },
        {
            "phone":"18570616136",
            "name":"\u718a\u9e4f"
        },
        {
            "phone":"12345678996",
            "name":"\u5f20\u4e09"
        }
    ]
}
</pre></td>
        <td>成功信息</td>
    </tr>
</table>

相关参数说明：

* sos_phone - SOS号码列表。
* phone_num - 常用联系人列表
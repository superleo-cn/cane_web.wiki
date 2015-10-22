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
    Phone_con: &5c0f&718a:13128988634,
               &718a&9e4f:18570616136,
               &007a&0068&0061:12345678996,
    {  
        "sign":"heart",
        "status":"Success",
        "data":{  
            "sos_one":"075585259076",
            "sos_two":"null",
            "gps_switch":1
        },
        "Phone_num":3
    }
}
</pre>
        </td>
        <td>有更新数。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "sign":"Not exist",
    "status":"No"
}
</pre>
        </td>
        <td>第一次开机注册不成功，心跳的时候发现没有注册，如果device_to_sim有此帐号，则自动注册，否则返回不存在。</td>
    </tr>
</table>

相关参数说明：

* Phone_con - 常用联系人,最多10个。因为底层用的c语言不能识别中文字符，所以要转码，用的是uft-8,转换为unicode。
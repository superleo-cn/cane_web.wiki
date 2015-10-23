<table>
    <tr>
        <td colspan="2">设置SOS号码和GPS开关接口 - /fw/public/gz-datas/updatedata?ak=${token} - POST</td>
    </tr>
    <tr>
        <td colspan="2">通过App去更新服务器上手杖的SOS号码和GPS开关接口。</td>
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
        <td>sos_one</td>
        <td>1号SOS号码</td>
    </tr>
    <tr>
        <td>sos_two</td>
        <td>2号SOS号码</td>
    </tr>
    <tr>
        <td>gps_switch</td>
        <td>是否开启GPS上报</td>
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
    "status":"Success"
}
</pre></td>
        <td>成功。</td>
    </tr>
</table>

相关参数说明：

* gps_switch - 控制手杖是否上报定位信息
* sos_one - 1号联系人
* sos_two - 2号联系人
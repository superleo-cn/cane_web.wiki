<table>
    <tr>
        <td colspan="2">查询状态信息接口 - /fw/public/gz-datas/getGzData?ak=${token} - POST</td>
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
    "sos_two":"111",
    "sos_one":"15255555",
    "phone_num":"13148865404",
    "has_new_data":1,
    "gps_switch":1
}
</pre></td>
        <td>返回服务器中当前手杖的配置信息。</td>
    </tr>
</table>

相关参数说明：

* gps_switch - 控制手杖是否上报定位信息
* sos_one - 1号联系人
* sos_two - 2号联系人
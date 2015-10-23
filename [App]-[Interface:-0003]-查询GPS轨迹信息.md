<table>
    <tr>
        <td colspan="2">查询状态信息接口 - /fw/public/gps-collections/devid_filter/UAST0009998/time/1427019180 - GET </td>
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
        <td>请求时间</td>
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
</table>

相关参数说明：

* gps_switch - 控制手杖是否上报定位信息
* sos_one - 1号联系人
* sos_two - 2号联系人
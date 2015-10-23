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
    "status":"success"
}
</pre></td>
        <td>成功信息。</td>
    </tr>
</table>

相关参数说明：

* flag - 0为GPS信息，1为基站信息。
* pageCount - 分页得到的总数，分页大小在后台自己配置
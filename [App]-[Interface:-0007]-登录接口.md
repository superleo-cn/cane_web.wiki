<table>
    <tr>
        <td colspan="2">登录接口 - /fw/public/loginJson - POST</td>
    </tr>
    <tr>
        <td colspan="2">登录接口，现在是个非常简单的实现，只要设备号存在就行。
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
    "status":"1"
}
</pre></td>
        <td>登录成功。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "status":"0"
}
</pre></td>
        <td>登录失败。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "status":"-1"
}
</pre></td>
        <td>登录后台出错。</td>
    </tr>
</table>

相关参数说明：

* sos_* - 电话号码格式
* phone_num - 注意这个是JSON格式
<table>
    <tr>
        <td colspan="2">获取常用联系人接口 -  - POST</td>
    </tr>
    <tr>
        <td colspan="2">获取常用联系人接口。</td>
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
    "status":"Success",
    "Phone_con":"\u5c0f\u718a:13128988634,
                 \u718a\u9e4f:18570616136,
                 \u5f20\u4e09:12345678996,",
    "Phone_num":3
}
</pre></td>
        <td>没有最新的数据。</td>
    </tr>
    <tr>
        <td>
<pre>
{  
    "status":"Failure"
}
</pre>
        </td>
        <td>缺少参数。</td>
    </tr>
</table>

相关参数说明:

* Phone_con - 联系人列表
* Phone_num - 联系人数量
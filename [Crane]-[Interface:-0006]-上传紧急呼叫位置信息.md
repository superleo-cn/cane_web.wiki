<table>
    <tr>
        <td colspan="2">上传紧急呼叫位置信息接口 - /fw/public/api/gz-data-apis/soslocation - POST</td>
    </tr>
    <tr>
        <td colspan="2">上传紧急呼叫位置信息。
<br /> state：报警处理状态，1代表电话已拨通，0代表电话未拨通。
<br /> Time：报警时间，以报警按钮按下时间为准。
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
        <td>latitude</td>
        <td>经度</td>
    </tr>
    <tr>
        <td>longitude</td>
        <td>纬度</td>
    </tr>
    <tr>
        <td>battery</td>
        <td>电池</td>
    </tr>
    <tr>
        <td>acc</td>
        <td>定位的精准度单位米</td>
    </tr>
    <tr>
        <td>cellId</td>
        <td>蜂窝小区ID的位置</td>
    </tr>
    <tr>
        <td>lac</td>
        <td>位置区码</td>
    </tr>
    <tr>
        <td>plmn</td>
        <td>移动公司识别号</td>
    </tr>
    <tr>
        <td>imsi</td>
        <td>SIM卡的唯一ID</td>
    </tr>
    <tr>
        <td>state</td>
        <td>报警处理状态</td>
    </tr>
    <tr>
        <td>time</td>
        <td>报警时间</td>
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
    "sign":"Success"
}
</pre></td>
        <td>返回结果。</td>
    </tr>
</table>

相关参数说明参加Home page。
## Description
This endpoint changes a passwords and also re-enables the deleted user.

## Method
GET

## Resource URL
https://api-nepgo.herokuapp.com/reset/:reset_id

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>reset_id</b><br><i>required</i></td>
<td><b>reset_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/reset/<b>reset_id</b></i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>
<pre lang="javascript">
{
    status: "200 OK"
}
</pre>
</td>
</tr>
</table>
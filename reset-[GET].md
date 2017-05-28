## Description
This endpoint creates a new **reset_id** and sends reset url to email.

## Method
GET

## Resource URL
https://api-nepgo.herokuapp.com/reset

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/reset?<b>token</b>=...</i></td>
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
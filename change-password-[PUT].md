## Description
This endpoint changes a password of a **user**.

## Method
PUT

## Resource URL
https://api-nepgo.herokuapp.com/user/:user_id/password

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user/.../password?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>user_id</b><br><i>required</i></td>
<td><b>user_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/user/<b>user_id</b>/password?token=...</i></td>
</tr>
</table>

**Body _application/json_**
<table>
<tr>
<td valign="top"><b>payload</b><br><i>required</i></td>
<td>Payload must be a valid json.</td>
<td> <pre lang="javascript">
{
    old_password: String[required],
    new_password: String[required],
    new_confirm_password: String[required]
}
</pre></td>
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
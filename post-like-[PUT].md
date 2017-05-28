## Description
This endpoint is for liking a **post**.

## Method
PUT

## Resource URL
https://api-nepgo.herokuapp.com/post/:post_id/like

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post/.../like?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>post_id</b><br><i>required</i></td>
<td><b>post_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/post/<b>post_id</b>/like?token=...</i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Returns the updated post</td>
<td>
<pre lang="javascript">
{
    status: "200 OK"
}
</pre>
</td>
</tr>
</table>
## Description
This endpoint deletes a **comment** in a **post**.

## Method
DELETE

## Resource URL
https://api-nepgo.herokuapp.com/post/:post_id/comment/:comment_id

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>optional</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post/.../comment/:comment_id?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>post_id</b><br><i>optional</i></td>
<td><b>post_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/post/<b>post_id</b>/comment/...?token=...</i></td>
</tr>
<tr>
<td valign="top"><b>comment_id</b><br><i>optional</i></td>
<td><b>comment_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/post/.../comment/<b>comment_id</b>?token=...</i></td>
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
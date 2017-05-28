## Description
This endpoint fetches list of **post**.

## Method
GET

## Resource URL
https://api-nepgo.herokuapp.com/post

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>optional</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>x-access-token</b><br><i>optional</i></td>
<td><b>x-access-token</b> to access the endpoint passed as request header</td>
</tr>
<tr>
<td valign="top"><b>role</b><br><i>optional</i></td>
<td><b>role</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>role</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>sector</b><br><i>optional</i></td>
<td><b>sector</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>sector</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>country</b><br><i>optional</i></td>
<td><b>country</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>country</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>city</b><br><i>optional</i></td>
<td><b>city</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>city</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>district</b><br><i>optional</i></td>
<td><b>district</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>district</b>=...&token=...</i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Fetches list or array of post</td>
<td>
<pre lang="javascript">
[{
    created: Date,
    updated: Date,
    title: String,
    description: String,
    sectors: [String],
    images: [String],
    user: Object,
    starts_at: Date,
    ends_at: Date,
    comments: [Object],
    likes: [Object],
    roles: [String],
    seen_by: [Object],
    country: String,
    city: String,
    district: String,
    approved: Boolean
},...]
</pre>
</td>
</tr>
</table>
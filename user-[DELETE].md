## Description
This endpoint deletes a **user**.

## Method
DELETE

## Resource URL
https://api-nepgo.herokuapp.com/user/:user_id

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>optional</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user/...?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>user_id</b><br><i>optional</i></td>
<td><b>user_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/user/<b>user_id</b>?token=...</i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Fetches list or array of user</td>
<td>
<pre lang="javascript">
{
    created: Date,
    updated: Date,
    name: String,
    role: String,
    email: String,
    phone: String,
    country: String,
    city: String,
    postal: String,
    address: String,
    image: String,
    sectors: [String],
    experiences: [String],
    profession: String,
    skills: [String],
    educations: [String],
    locale: String,
    extra_info: String
}
</pre>
</td>
</tr>
</table>
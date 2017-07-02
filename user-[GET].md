## Description
This endpoint fetches list of **user**.

## Method
GET

## Resource URL
https://api-nepgo.herokuapp.com/user

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>optional</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>x-access-token</b><br><i>optional</i></td>
<td><b>x-access-token</b> to access the endpoint passed as request header</td>
</tr>
<tr>
<td valign="top"><b>ids</b><br><i>optional</i></td>
<td><b>ids</b> pass this is a query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>ids=[String,String....]</b>&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>role</b><br><i>optional</i></td>
<td><b>role</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>role</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>sector</b><br><i>optional</i></td>
<td><b>sector</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>sector</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>country</b><br><i>optional</i></td>
<td><b>country</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>country</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>city</b><br><i>optional</i></td>
<td><b>city</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>city</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>district</b><br><i>optional</i></td>
<td><b>district</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>district</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>email</b><br><i>optional</i></td>
<td><b>email</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>email</b>=...&token=...</i></td>
</tr>
<tr>
<td valign="top"><b>skills</b><br><i>optional</i></td>
<td><b>skills</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>skills</b>=...&token=...</i></td>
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
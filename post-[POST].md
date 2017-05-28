## Description
This endpoint creates a new **post**.

## Method
POST

## Resource URL
https://api-nepgo.herokuapp.com/post

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>token</b>=...</i></td>
</tr>
</table>

**Body _application/json_**
<table>
<tr>
<td valign="top"><b>payload</b><br><i>required</i></td>
<td>Payload must be a valid json.</td>
<td> <pre lang="javascript">
{
    title: String,
    description: String[required],
    sectors: [String][required],
    images: [String],
    starts_at: Date,
    ends_at: Date,
    roles: [String],
    country: String,
    city: String,
    district: String
}
</pre></td>
</tr>
</table>


## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Returns the created user</td>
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
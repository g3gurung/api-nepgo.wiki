## Description
This endpoint creates a new **user**.

## Method
POST

## Resource URL
https://api-nepgo.herokuapp.com/user

## Payload

**Body _application/json_**
<table>
<tr>
<td valign="top"><b>payload</b><br><i>required</i></td>
<td>Payload must be a valid json.</td>
<td> <pre lang="javascript">
{
    name: String[required],
    roles: [String],
    email: String[required],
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
    extra_info: String,
    password: String[required],
    confirm_password: String[required, must match the password above]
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
    roles: [String],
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
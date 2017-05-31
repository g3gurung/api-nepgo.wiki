## Description
This endpoint updates a **post**.

## Method
PUT

## Resource URL
https://api-nepgo.herokuapp.com/post/:post_id

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>post_id</b><br><i>required</i></td>
<td><b>post_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/post/<b>post_id</b>?token=...</i></td>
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
    description: String,
    sectors: [String],
    images: [String],
    video: String,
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
<td>Returns the updated post</td>
<td>
<pre lang="javascript">
{
    created: Date,
    updated: Date,
    title: String,
    description: String,
    sectors: [String],
    images: [String],
    video: String,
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
}
</pre>
</td>
</tr>
</table>
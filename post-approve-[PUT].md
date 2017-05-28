## Description
This endpoint approves a **post**. Only accessible to moderators and admins.

## Method
PUT

## Resource URL
https://api-nepgo.herokuapp.com/post/:post_id/approve

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/post/.../approve?<b>token</b>=...</i></td>
</tr>
<tr>
<td valign="top"><b>post_id</b><br><i>required</i></td>
<td><b>post_id</b> to access the endpoint passed as a path param<br><br><i>Example: https://api-nepgo.herokuapp.com/post/<b>post_id</b>/approve?token=...</i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Returns the approved post</td>
<td>
<pre lang="javascript">
{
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
}
</pre>
</td>
</tr>
</table>
## Description
This endpoint fetches a **signed url** and a payload **data**. For uploading file to AWS-S3 which will expire after certain minutes.

## Method
GET

## Resource URL
https://api-nepgo.herokuapp.com/sign-s3

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>optional</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/sign-s3?<b>token</b>=...&file-type=...</i></td>
</tr>
<tr>
<td valign="top"><b>x-access-token</b><br><i>optional</i></td>
<td><b>x-access-token</b> to access the endpoint passed as request header</td>
</tr>
<tr>
<td valign="top"><b>file-type</b><br><i>optional</i></td>
<td><b>file-type</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/sign-s3?token=...&<b>file-type</b>=...</i></td>
</tr>
</table>

## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Fetches signed url</td>
<td>
<pre lang="javascript">
{
    signedRequest: Data,
    url: String
}
</pre>
</td>
</tr>
</table>
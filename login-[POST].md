## Description
This URL endpoint used for logging into the app.

## Method
POST

## Resource URL
https://api-nepgo.herokuapp.com/login

## Payload

**Body _application/json_**
<table>
<tr>
<td valign="top"><b>payload</b><br><i>required</i></td>
<td>Payload must be a valid json.</td>
<td> <pre lang="javascript">{
    "email": string[required], 
    "password": string[required]
}</pre></td>
</tr>
</table>


## Response
<table>
<tr>
<td valign="top"><b>200</b><br><i>Success</i></td>
<td>Returns the created hub</td>
<td>
<pre lang="javascript">
{  
   "user": Object,
   "token": string,
   "expiry_date": timestamp in millesconds-> this is usually after 24h 
}
</pre>
</td>
</tr>
</table>
## Description
This endpoint creates a new **user**.

## Method
POST

## Resource URL
https://api-nepgo.herokuapp.com/user

## Payload
**URL query paramaters**
<table>
<tr>
<td valign="top"><b>token</b><br><i>required</i></td>
<td><b>token</b> to access the endpoint passed as query string<br><br><i>Example: https://api-nepgo.herokuapp.com/user?<b>token</b>=...</i></td>
</tr>
</table>

**Body _application/json_**
<table>
<tr>
<td valign="top"><b>payload</b><br><i>required</i></td>
<td>Payload must be a valid json.</td>
<td> <pre lang="javascript">{
    "name": string[required], 
    "source_type": number[required], 
    "hub_admin_ids":[string], 
    "qa_ids": [string],
    "junior_freelancer_ids": [string],
    "senior_freelancer_ids": [string]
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
   "id":string,
   "name":string,
   "source_type":number,
   "hub_admin_ids":[  
      string
   ],
   "qa_ids":[  
      string
   ],
   "junior_freelancer_ids":[  
      string
   ],
   "senior_freelancer_ids":[  
      string
   ],
   "created_at":timestamp,
   "updated_at":timestamp
}
</pre>
</td>
</tr>
</table>
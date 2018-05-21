To use the AGCOD system, there is a one-time setup of the following steps.  Once you have completed each step, proceed to the <a href="https://s3-us-west-2.amazonaws.com/incentives-api-setup/index.html"> API Integration Guide</a>.

## 1. Assignment of Partner ID
Your Account Manager will provide you with a unique, 5-character, case-sensitive Partner ID.  This identifier is required in all requests to the AGCOD service.  If you have not received a Partner ID, contact your Account Manager or <a href='mailto:giftcardsales@amazon.com&amp;subject=Partner ID for AGCOD'>giftcardsales@amazon.com</a>.

## 2. Setup AWS Accounts
The AGCOD service imposes access control on incoming requests from partners.  To gain access to make requests, follow the steps below.  Note that you will need separate accounts and keys for sandbox and production environments.
<br>i. Go to <a href='http://aws.amazon.com'>http://aws.amazon.com</a> and click on the "Create an AWS account" button.  Use a valid email address with your company domain.  None of the free domains such as Gmail, Hotmail, or Yahoo, etc., will work.  Credit card info is required for verification only.  You will not be charged if the AWS account is used solely for AGCOD service.
<br>ii. Register two separate AWS accounts for Sandbox and Production.  We recommend setting up unique email addresses for each account, such as 'awsdev-test@companyname.com' and 'awsdev-prod@companyname.com'.
<br>iii. After creating AWS accounts, login to the AWS portal.  Click Security Credentials at the top right of the screen and check if the Access Key ID is listed.  If not, click on the "Create a new Access Key" link to generate a new one.  Do not create a key for Identity and Access Management (IAM), because it is not compatible with AGCOD.

## 3. Maximum Transaction Amounts
Different countries have different regulations on the upper limit for stored value.
<table style="width: 50%;" border="2">
<tbody>
<tr>
<td><strong>&nbsp;Country</strong></td>
<td>&nbsp;US</td>
<td>&nbsp;CA</td>
<td>&nbsp;MX</td>
<td>&nbsp;FR</td>
<td>&nbsp;IT</td>
<td>&nbsp;ES</td>
<td>&nbsp;DE</td>
<td>&nbsp;UK</td>
<td>&nbsp;CN</td>
<td>&nbsp;JP</td>
<td>&nbsp;AU</td>
</tr>
<tr>
<td><strong>&nbsp;Denomination</strong></td>
<td>&nbsp;$0.01-$2000</td>
<td>&nbsp;$0.01-$5000</td>
<td>&nbsp;$0.01-$5000</td>
<td>&nbsp;€0.01-€5000</td>
<td>&nbsp;€0.01-€5000</td>  
<td>&nbsp;€0.01-€5000</td>
<td>&nbsp;€0.01-€5000</td>
<td>&nbsp;£0.01-£5000</td>
<td>&nbsp;¥0.01-¥500000</td>
<td>&nbsp;¥0.01-¥500000</td>
<td>&nbsp;$0.01-$5000</td>
</tr>
</tbody>
</table>

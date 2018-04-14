## Use Cases
AGCOD provides an unique, client-controlled experience in a secure way, while removing the need for inventory storage.  There are a variety of use cases, including but not limited to:<br>
* Customer acquisition<br>
* Employee incentives<br>
* Points exchange<br>
* Loyalty programs<br>

## Guidelines for AGCOD Data Storage / <a href='https://s3.amazonaws.com/AGCOD/tech_spec/AGCOD+Data+Storage.pdf'>PDF version</a>
<p>
To stay in compliance with the <a href='https://www.amazon.com/gp/help/customer/display.html?nodeId=202120960'>contract terms and conditions</a>, partners should abide by the following:<br>
* Partners should generate unique RequestIds for each new call to the API.<br>
* Partners should store RequestIds and GC IDs in their systems.<br>
* If Partners retain gift card (GC) claim codes temporarily, they must be disposed of after the partner has delivered the GC to the customer.<br>
* Amazon will store the claim code on behalf of the partner.  Partners can retrieve GC claim codes by submitting the original request.<br>
* Partners who wish to cancel codes must do so within 15 minutes of creation.<br>
* Note that for Login and Receive, there is no GC ID in the load request.  Partners should retain the RequestId in case they need to void a request.<br>

## Reseller Info
If you are an Amazon Gift Cards Reseller, click here for important additional information.

## Legal
By integrating with and using the AGCOD API, you (on behalf of yourself or the business you represent) agree to be bound by the Amazon Incentives API Services Terms located at <a href="https://www.amazon.com/gp/help/customer/display.html?nodeId=202120960">https://www.amazon.com/gp/help/customer/display.html?nodeId=202120960</a>.


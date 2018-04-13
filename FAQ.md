Q.1	I am getting “javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target” error when I run the sample code? 
<br>A.1	This might be caused by not having the “VeriSign Class 3 Public Primary Certificate Authority – G5” and/or “Verisign Class 3 Secure Server CA – G3” CA cert, (see screenshot below) which is the root/intermediate CA signer of the SSL cert used at our endpoints, in your Java keystore. 
<br>The cert should be automatically populated when you install JRE/JDK on the machine where Eclipse (or other IDE) is installed.  You can use the built-in Java keytool (only available in JDK, not JRE) to import the cert to the Java keystore or run the sample code from a different machine with the root/intermediate CA signer cert installed. Importing CA cert is outside the scope of AGCOD support.  Reference the links below for more additional information.  Also, consult your Java/Eclipse documentation if you need additional help on the following methods.
<br>Method 1 - this method may be challenging, but has proven to resolve the issue.
<br>http://javarevisited.blogspot.com/2012/03/add-list-certficates-java-keystore.html 
<br>http://wiki.eclipse.org/Generating_a_Private_Key_and_a_Keystore 

<br>Method 2 – may be easier for you 
<br>Alternatively, you can import the cert to the Java keystore using an Eclipse plug-in call keytool http://keytool.sourceforge.net/installing.html  or http://sourceforge.net/projects/keytool/?source=pdlp  
Once the plug-in is installed, configure the keystore location (your keystore location might vary depending on your OS or location of your keystore). Default keystore password is “Changeit” (without double quotes).
<br>Q.2	I am getting “ <Message>The security token included in the request is invalid.</Message>” error. 
<br>A.2	This might be caused by an invalid AWS Access Key. Verify your AWS Access Key is correct, and that it is for the correct environment (Sandbox vs. Production), and confirm the locale for the endpoint being used.
<br>Q.3	I am getting “The String-to-Sign should have been 'AWS4-HMAC-SHA256/…./us-east-1/AGCODService/aws4_request…..'”  error. 
<br>A.3	This might be caused by an invalid AWS Access Key. Verify your AWS Access Key is correct, and that it is for the correct environment (Sandbox vs. Production), and confirm the locale for the endpoint being used. Also, make sure to prefix the key qualifier “AWS4” to the AWS Secret Key when constructing the derived signing key (kSecret) per http://docs.aws.amazon.com/general/latest/gr/sigv4-calculate-signature.html.  
<br>Q.4	I am getting “F500” error.  
<br>A.4	Contact amazon-gcws-setup@amazon.com; include your Partner ID so that our developers can easily identify your account. In your communication please provide as much of the following information as possible (as applicable).
<br>•	Complete Request/Response pair of your call to the AGCOD Gateway
<br>•	Complete endpoint URL used (including the Server URL) to make the request
<br>•	The StringToSign used in the request, if not already in the Request/Response above
<br>•	The corresponding signature of the StringToSign used, if not already in the Request/Response above
<br>•	Approximate time (with time zone) of your request (the time zone that is configured on the machine issuing the above request)
<br>•	Programming language used
<br>•	Any recent changes (both programming and infrastructure) on your end
<br>•	Screenshot of error
<br>•	Partner’s technical contact email/phone #
<br>•	Partner’s time zone

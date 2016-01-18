# Using Mailjet Email Service from HANA Cloud Platform

This project should be used as a starting point for implementing HCP applications (in Java) using Mailjet's email service capabilities. It exemplifies the basic usage of Mailjet's APIs from an application deployed on HANA Cloud Platform (HCP). For advanced usage, please have an in-depth look at [Mailjet's official documentation](https://mailjet.com/docs).

The current guide describes 3 scenarios:
- [Sending emails via SMTP](#smtp_example)
- [Sending emails using Mailjet's Web API](#http_example)
- [Sending emails using Mailjet's Java library](#mailjet_library_example)

## Preliminaries

In order to use the Mailjet email service, one must first sign up on [mailjet.com](http://mailjet.com). For the newly created account Mailjet provides an API Key and a Secret Key to access the Mailjet API. These credentials can be retrieved [here](https://app.mailjet.com/account/api_keys).

## <a name='smtp_example'></a>Sending emails via SMTP
The HCP platforms allows external SMTP calls through [mail destinations](https://help.hana.ondemand.com/help/frameset.htm?a191df7fa8f84be18578b3da3dd10654.html). For using Mailjet, one should define a mail destination as follows (at application level):
```INI
Type=MAIL
Name=MAILJETSMTP
mail.description=Mailjet SMTP destination
mail.user=<<your Mailjet API Key>>
mail.password=<<your Mailjet Secret Key>>
mail.transport.protocol=smtp
mail.smtp.host=in-v3.mailjet.com
mail.smtp.port=587
mail.smtp.auth=true
mail.startttls.enable=true
```
You may copy and paste the previous destination description in a text file, replace the mail.user and mail.password values and import it either via the Cloud Cockpit, either via Eclipse.

Then, in your code, you will have to "read" the destination:
```Java
@Resource(name = "mail/MAILJETSMTP") 
private Session mailSession;
```
Don't forget to import `javax.mail.Session` (and other `javax.mail` classes).

Now, for assembling an email message to be sent via SMTP, you may start from the following [example code](https://github.com/SAP/cloud-mail-mailjet/blob/master/src/main/java/com/sap/cloud/samples/mailjetmaildemo/send/SmtpMail.java#L29-L45):
```Java
mimeMessage = new MimeMessage(mailSession);
try {
	InternetAddress[] fromAddress = InternetAddress.parse(this.getFrom());
    InternetAddress[] toAddresses = this.buildToAddresses();

	mimeMessage.setFrom(fromAddress[0]);
    mimeMessage.setRecipients(RecipientType.TO, toAddresses);
    mimeMessage.setSubject(this.getSubject(), "UTF-8");
    MimeMultipart multiPart = new MimeMultipart("alternative");
    MimeBodyPart part = new MimeBodyPart();
    part.setText(this.getBody(), "utf-8", "plain");
    multiPart.addBodyPart(part);
    mimeMessage.setContent(multiPart);
} catch (Exception e) {
	LOGGER.error("There was an error when initializing the mail message:");
	LOGGER.error(e.getMessage());
}
```
After the message has been assembled, it can be sent using the following [snippet](https://github.com/SAP/cloud-mail-mailjet/blob/master/src/main/java/com/sap/cloud/samples/mailjetmaildemo/send/SmtpMail.java#L46-L63):
```Java
try {
	transport = mailSession.getTransport();
	    transport.connect();
	transport.sendMessage(mimeMessage, mimeMessage.getAllRecipients());
	return "Sent"; // TODO send information equivalent to the HTTP return
} catch (Exception e) {
	LOGGER.error("Sending mail with SMTP via Mailjet API failed!", e);
	LOGGER.error(e.getMessage());
} finally {
	// Close transport layer
	if (transport != null) {
		try {
		    transport.close();
		} catch (MessagingException e) {
		    throw new MailException(e);
		}
	}
}
```
Now you may execute the code in the following manner (suppose you are doing it from a [servlet](https://github.com/SAP/cloud-mail-mailjet/blob/master/mailjetmaildemo/src/main/java/com/sap/cloud/samples/mailjetmaildemo/SendServlet.java#L22)), and make a POST call with parameters `from`, `to`, `subject`, `body`:
```Java
String from = request.getParameter("fromaddress");
String to = request.getParameter("toaddress");
String subjectText = request.getParameter("subjecttext");
String mailText = request.getParameter("mailtext");

AbstractMail mail = MailFactory.getMail(MailType.SMTP_MAIL);

MailjetClient mailjetClient = MailjetClient.getInstance(getServletContext(), mailSession);

try {
	mail.composeMail(from, to, subjectText, mailText);
	String sendResult = mail.send(mailjetClient);
} catch (Exception e) {
	e.printStackTrace();
}
```
## <a name='http_example'></a> Sending emails using Mailjet's Web API
The HCP platforms allows external HTTP calls through [http destinations](https://help.hana.ondemand.com/help/frameset.htm?b068356dd7c34cf7ad6b6023deeb317d.html). For using [Mailjet's Web API](http://dev.mailjet.com/email-api/v3/apikey/), one should define an http destination as follows (at account or application level):
```INI
Name=MAILJETAPI
URL=https://api.mailjet.com/v3/
ProxyType=Internet
Type=HTTP
CloudConnectorVersion=2
Authentication=BasicAuthentication
user=<<your Mailjet API Key>>
password=<<your Mailjet Secret Key>>
```
Just as in the previous case, simply replace the user and password values and import the destination either via the Cloud Cockpit, either via Eclipse.
To make use of it, first insert the following lines in your [web.xml](https://github.com/SAP/cloud-mail-mailjetblob/master/src/main/webapp/WEB-INF/web.xml) file:
```XML
<resource-ref>
	<res-ref-name>connectivity/DestinationFactory</res-ref-name>
	<res-type>com.sap.core.connectivity.api.DestinationFactory</res-type>
</resource-ref>
```
Then, in your [code](https://github.com/SAP/cloud-mail-mailjet/blob/master/mailjetmaildemo/src/main/java/com/sap/cloud/samples/mailjetmaildemo/MailjetClient.java#L60-L67), initialize the destination:
```JAVA
Context ctx;
try {
	ctx = new InitialContext();
	DestinationFactory destinationFactory = (DestinationFactory)ctx.lookup(DestinationFactory.JNDI_NAME);
	mailjetDestination = (HttpDestination) destinationFactory.getDestination(MAILJET_API_DESTINATION);
} catch (NamingException | DestinationNotFoundException e) {
	e.printStackTrace();
}
```
For more information about the use of http destinations, please refer to the examples and instructions given [here](https://help.hana.ondemand.com/help/frameset.htm?e592cf6cbb57101495d3c28507d20f1b.html).

Next, we're going to make a POST call to the endpoint URL responsible for sending emails as specified on Mailjet's [API reference page](http://dev.mailjet.com/guides/#sending-a-basic-email). This call has some mandatory parameters.

The Java code for making such a call might look like (see files [HttpMail.java](https://github.com/SAP/cloud-mail-mailjet/blob/master/mailjetmaildemo/src/main/java/com/sap/cloud/samples/mailjetmaildemo/send/HttpMail.java#L23-L52) and [MailjetClient.java](https://github.com/SAP/cloud-mail-mailjet/blob/master/mailjetmaildemo/src/main/java/com/sap/cloud/samples/mailjetmaildemo/MailjetClient.java#L101-L121)):
```JAVA
public String send() throws MailException {
	try {
		String extraURL = MailjetClient.actionSuffix.SEND.suffix();
		return sClient.makeAPIPOSTCall(extraURL, makeJsonParams());
	} catch (IOException | URISyntaxException | DestinationException e) {
    	throw new MailException("There was an exception while sending a mail via Mailjet HTTP API: " + e.getMessage());
	}
}

private JSONObject makeJsonParams() {
	JSONObject jsonParams = new JSONObject();

	jsonParams.put("FromEmail", getFrom());
	jsonParams.put("FromName", getFrom()); // TODO

	List<Map<String, String>> recList = new ArrayList<>();
	for (int i = 0; i < getTo().size(); i++) {
		Map<String, String> curRec = new HashMap<String, String>();
		curRec.put("Email", getTo().get(i));
		curRec.put("Name", getToName().get(i));
		recList.add(curRec);
	}
	JSONArray recipients = new JSONArray(recList);
	jsonParams.put("Recipients", recipients);

	jsonParams.put("Subject", getSubject());
	jsonParams.put("Text-part", getBody());

	return jsonParams;
}

public String makeAPIPOSTCall(String extraURL, JSONObject data)
		throws ClientProtocolException, URISyntaxException, DestinationException, IOException {
	return makePOSTCall(mailjetDestination, extraURL, data.toString());
}

protected String makePOSTCall(HttpDestination destination, String extraURL, String data)
		throws URISyntaxException, DestinationException, IOException, ClientProtocolException {
	String url = destination.getURI() + extraURL;
	HttpClient client = destination.createHttpClient();
	HttpConnectionParams.setConnectionTimeout(client.getParams(), 10000);

	HttpPost request = new HttpPost(url);

	request.setHeader("Content-type", "application/json");
	request.setHeader("Accept", "application/json");
	request.setEntity(new StringEntity(data, "UTF-8"));

	HttpResponse response = client.execute(request);//httpContextsMap.get(client));
	System.err.println(response.getStatusLine().toString());
	return EntityUtils.toString(response.getEntity());
}
```
## <a name='mailjet_library_example'></a> Sending emails using Mailjet's Java library

Mailjet offers a Java library for sending emails that can be found [here](https://github.com/mailjet/mailjet-apiv3-java). Though not fully applicable in the context of an HCP application, it provides useful functionality that simplifies e.g. the creation of Mailjet emails compatible.

To use the Mailjet Java Wrapper on HCP, include the library in your application, e.g. by putting a copy of the library into your _WebContent/WEB-INF/lib_ folder. If you have a Maven project: since the Mailjet Java Wrapper is not available on Maven Central, one possible way of using the library is to create an in-project repository and to put a copy there (e.g. into _repo/com/mailjet/client/3.0.0/) and include the repository and the corresponding dependency in the pom.xml file.
```XML
<repository>
	<id>repo</id>
	<name>In Project Repo</name>
	<releases>
		<enabled>true</enabled>
		<checksumPolicy>ignore</checksumPolicy>
	</releases>
	<snapshots>
		<enabled>false</enabled>
	</snapshots>
	<url>file://${project.basedir}/repo</url>
</repository>
...
<dependency>
	<groupId>com.mailjet</groupId>
	<artifactId>client</artifactId>
	<version>1.0-SNAPSHOT</version>
</dependency>
```

You cannot use the [MailjetClient](https://github.com/mailjet/mailjet-apiv3-java/blob/master/src/main/java/com/mailjet/client/MailjetClient.java) provided in the library because in HCP applications, the HTTP client and the user authorization is handled via destinations (as described above). Yet, you may use the other aspects of the library, e.g. methods to assemble the request to be send to Mailjet (see [sample code](https://github.com/SAP/cloud-mail-mailjet/blob/master/mailjetmaildemo/src/main/java/com/sap/cloud/samples/mailjetmaildemo/send/HttpMailWithWrapper.java)):
```JAVA
public String send() throws MailException {
	try {
		MailjetRequest email = new MailjetRequest(Email.resource)
		                    .property(Email.FROMNAME, getFrom()) // TODO
		                    .property(Email.FROMEMAIL, getFrom())
		                    .property(Email.SUBJECT, getSubject())
		                    .property(Email.TEXTPART, getBody())
		                    .property(Email.RECIPIENTS, getRecipients(getTo()))
		                    .property(Email.MJCUSTOMID, "JAVA-Email");
		String extraURL = MailjetClient.actionSuffix.SEND.suffix();
		return sClient.makeAPIPOSTCall(extraURL, email.getBody());
	} catch (AddressException | URISyntaxException | DestinationException | IOException e) {
    	throw new MailException("There was an exception sending mail via Mailjet HTTP API: " + e.getMessage());
	}
}

private JSONArray getRecipients(ArrayList<String> to) throws AddressException {
	JSONArray recipients = new JSONArray();
	for (String toItem : to) {
		recipients.put(new JSONObject().put(Contact.EMAIL, toItem));
	}
	return recipients;
}


```


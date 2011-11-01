**<a href="http://www.docusign.com/devcenter">DocuSign eSignature Developer Center</a>**

**First Step**  
[[Getting Started with the DocuSign API SDK]]

**Important Links**  
[Developer Center Homepage](http://docusign.com/devcenter)  
[Community Forums](http://community.docusign.com)

**Code Walkthroughs**  
[[Code Walkthrough _ Create And Send Envelope|Code Walkthrough-_-Create And Send Envelope]]  
[[Code Walkthrough _ The RequestStatus methods|Code Walkthrough-_-The RequestStatus methods]]  
[[Code Walkthrough _ Retrieving Documents from DocuSign|Code Walkthrough-_-Retrieving Documents from DocuSign]]  
[[Code Walkthrough _ Signer Attachments|Code Walkthrough-_-Signer Attachments]]  
[[Code Walkthrough _ Embedded Signing|Code Walkthrough-_-Embedded Signing]]  
[[Code Walkthrough _ Anchor Tabs|Code Walkthrough-_-Anchor Tabs]]  

**Concepts**  
[[Concepts _ Tabs|Concepts-_-Tabs]]  
[Concepts _ Recipients](https://github.com/docusign/DocuSign-eSignature-SDK/wiki/Concepts_Recipients)

**Terms to Know**  
`Integrator Key` - Identifies a single integration. Every API request includes the Integrator Key and a Username(Email)/Password combination.  
`Envelope` - Just like a normal Postal Envelope. It contains components like Documents, Recipients, and Tabs.  
`Document` - The PDF, Doc, Image, or other item you want signed. If it is not a PDF you must include the File Extension in the API call.  
`Tab` - Tied to a position of a Document and defines what happens there. For example, you have a SignHere Tab wherever you want a Recipient to sign.  
`Recipient` - The person (people) you want to send the Envelope to. Requires a UserName and Email.  
`Captive Recipient` - Recipient signs in an iFrame on your website instead of receiving an email.  
`PowerForm` - A pre-created Envelope that you can launch instead of writing server-side code.  

**Popular API Methods**  
`CreateAndSendEnvelope` - Create Envelope, specify Recipients, Documents, and Tabs on the Documents within that Envelope. Recipient(s) receive an email with a link back to DocuSign to Sign the Envelope.  
`CreateAndSendEnvelopeFromTemplates` - Create an Envelope from a Template on your account.  
`RequestSenderToken` - Edit the Envelope in the DocuSign Tagger before sending.  
`RequestRecipientToken` - Used for Embedded Signing where you don't want the (Captive) Recipient to leave your website.  
`RequestStatus` - Detailed information about an existing Envelope.  
`RequestPDF` - Get a copy of the Envelope PDF  

**Debugging SOAP traces**    
* .NET directions: [[How to acquire a SOAP trace for debugging (Windows)]]  
* Ruby directions: [[How to acquire a SOAP trace for debugging Ruby]]  

**NetBeans and DocuSign API**  
[[Accessing DocuSign API from Java using NetBeans]]  

**Blog Posts**  
<a href="http://www.docusign.com/node/2406">Create DocuSign HTTP Header Authentication in .NET</a> - Oct. 17, 2011  
<a href="http://www.docusign.com/node/2388">API Typography</a> - Oct. 6, 2011  
<a href="http://www.docusign.com/node/2380">Populate Dynamic Tabs in a Template</a> - Oct. 3, 2011  
<a href="http://www.docusign.com/node/2379">DocuSign and Twilio - Void Envelopes by Phone</a> - Sept. 30, 2011  

**Knowledge Base**  
[How to Get and Set Up Your Integrator Key](http://community.docusign.com/t5/Announcements-Knowledge-Base/How-to-Get-and-Setup-Your-Integrator-Key/ta-p/4587)  
[DocuSign Certification Steps](http://community.docusign.com/t5/Announcements-Knowledge-Base/DocuSign-Certification-Steps/ta-p/3417)  


Want to see more walkthroughs or best practices? Let us know! If you have any contributions you can also edit this Wiki to help other DocuSign API developers. 
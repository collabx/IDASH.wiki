Questions we would like to explore/answer:

1. How much data and what data can we store in a OpenID Provider?  Can a person store information about the several business they own?  How would the UX look like?

**Regarding the data:** For some basic information about what OpenID Connect (and isn't) see Justin Richer's classic slide deck on the topic, here: http://kit.mit.edu/sites/default/files/documents/OpenID-Connect-MIT-Tech-Talk-webpdf.pdf 

The authoritative definition of OpenID Connect data, interactions and flows are specified in the published standard, here: http://openid.net/specs/openid-connect-core-1_0.html 

To understand literally what information is passed and under what conditions it is passed, it is instructive to explore how various software that implements the OpenID Connect can have standards conformance and expected interoperability performance tested.  For that information, check the "features" and "feature tests" available here: http://osis.idcommons.net/wiki/OC5:OpenID_Connect_Interop_5

To learn more about the difference between OpenID Connect and "OpenID" review the faq, here: http://openid.net/connect/faq.  OpenID Connect fully implements OAuth 2 and can be thought of as a "superset" of OAuth 2.  

**Regarding "Can a person store information about the several business they own?  How would the UX look like?"** First, the UX is not specified in the standard.  It is not possible to answer what the URL necessarily would look like.  Various design options could be explored.  The question of storing data is difficult to follow in the context of OpenID Connect.  It sounds like a question of data storage for which a storage capability, such as dropbox, is relevant.  By contrast, OpenID Connect enabled Identity Providers and Relying Parties only store relatively little data about the account holder and most other data is the subject of user-controlled sharing from a "protected resource". The protected resource could be a contacts list or a live feed of data just as mobile geo-location. Think of that information as stored elsewhere such as a database or file storage service.  This is just an OAuth 2 user permission.  

2.  Can a Relying Party ask the OpenID Provider to store information?  For example, I authenticate using OpenID Connect, and give the Relying Party the EIN for my business, can the Relaying Party ask the OpenID Provider to remember the EIN?  If so is the EIN only passed back to the Relaying Party that asked to store it?  If this is true, could I create a OpenID Provider that could impersonate someone in this process?

If the EIN were structured as an "Identity Attributed" then it would be relatively easy enable permission by the Account Holder to grant authorization to a third party service.  In general, however, the question appears to presuppose use cases that are beyond the scope of the OpenID Connect standard.  Certain data is exchanged but the nature of the interaction is not one party asking another to store something for it, as though it were dropbox or a bus station locker.  

3. Can I use two different OpenID Connect to authenticate to a single Relying Party?

This depends on context but in general people can use as many accounts as they want at one time or over any period of time.  
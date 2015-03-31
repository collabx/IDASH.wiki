Questions we would like to explore/answer:

1. How much data and what data can we store in a OpenID Provider?  Can a person store information about the several business they own?  How would the UX look like?

2.  Can a Relying Party ask the OpenID Provider to store information?  For example, I authenticate using OpenID Connect, and give the Relying Party the EIN for my business, can the Relaying Party ask the OpenID Provider to remember the EIN?  If so is the EIN only passed back to the Relaying Party that asked to store it?  If this is true, could I create a OpenID Provider that could impersonate someone in this process?

3. Can I use two different OpenID Connect to authenticate to a single Relying Party?
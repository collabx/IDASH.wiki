## March 20, Updating Code Base: 

* Here is an issue in the repo of the project owner asking for advice on how best to update the code base so as to enable support for more than one IdP:  

https://github.com/jumbojett/Wordpress-OpenID-Connect-Login/issues/5

* Also of interest is this repo with a bare bones PHP OIDC implementation (but note - it does not support dynamic registration):    
https://github.com/jumbojett/OpenID-Connect-PHP 

## July, 2014 Proof of Concept Deployment 

----- Original Message -----
...
Thanks for reaching out. As I mentioned to Dazza, there’s an existing open source implementation of OpenID Connect for Wordpress that you will probably want to look at instead of writing something from scratch. That’s available here:

https://github.com/jumbojett/Wordpress-OpenID-Connect-Login

This is based on a generic PHP library, available here:

https://github.com/jumbojett/OpenID-Connect-PHP/

That generic library has been adapted to a number of different PHP clients, including Wordpress (above), Elgg, MediaWiki, and some others that I’m sure I’m forgetting.

I would suggest installing and configuring the Wordpress plugin to an instance, and getting that to connect to the MIT server. Let me know if you have any questions.

— Justin
<opendID-connect-integration-workflow.pdf>

...
On Thu, Jul 17, 2014 at 8:04 AM, Justin Richer <jricher@mit.edu> wrote:
In my opinion, we should really shoot for having a site where both MIT and MITRE people can log in simultaneously, in order to facilitate collaboration. I believe the existing Wordpress plugin that I linked only speaks to a single IdP at the moment, so you may have to adapt it to connect to multiple IdPs. Changes like that should certainly be pushed back to the plugin's author.

 -- Justin

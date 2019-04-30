# Cytoscape App Store Site Administration

## Points of Contact
* Server Hosting and Network: JSOE in Computer Science building at UCSD - 132.239.8.177
  * Willy Markuske wmarkuske[at]ucsd.edu ** Primary admin
  * Rachel Hassett rhassett[at]eng.ucsd.edu ** JSOE primary admin
  * Todd Clopine tclopine[at]eng.ucsd.edu
  * Ian Kaufman ikaufman[at]eng.ucsd.edu

## Emergency things to try (pending proper administrator)
> Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock
  1. sudo service apache2 restart
  1. sudo service mysql restart
  1. hold breath while attempting to reloading page...

## _Contact Us_ emails

When a user fills out the form on the "Contact Us" page, the site sends an email to the site administrator's email address (defined in ```conf.emails.CONTACT_EMAIL```). This email is sent out by the automated email account defined in ```conf.emails.EMAIL_HOST_USER```. Thus, when the administrator receives the email, it will be from the automated email account, ''not'' from the user who filled out the "Contact Us" form. The first line in the email contains the user's email address.

When responding to _Contact Us_ emails, remember to change the reply address to the user's email address.

## 2.x plugin submissions

2.x plugins are managed by UCSD's chianti server. When a developer submits a 2.x plugin, it goes to chianti, __not__ to the App Store. When a plugin submission is approved, plugins.xml is updated, and an automatic email is sent by Barry.

To update the app page to reflect the update to plugins.xml:

 1. Go to the App Store and make sure you're signed in a staff account.
 1. In the user menu, click __2.x Plugin Management__.
 1. In the plugin name field, enter the name of the 2.x plugin whose page you want to update.
 1. The page will present details about the plugin it obtained from plugins.xml. Check these details.
 1. If the details are correct, click on the blue button on the bottom right.

## 3.0 app submissions

When a jar is submitted to the App Store, the site sends an automated email to the administrator's email address (defined in ```conf.emails.CONTACT_EMAIL```). Even if the app is not approved in the final step by the author, the administrator receives an email. This is done so that the administrator can monitor all submissions.

If an app page already exists for the 3.0 jar submission, the new release becomes immediately available. The administrator will receive an automated email about the submission.

If the app is new, the jar submission requires approval by staff. Sign in as staff, then go to the App Store site. In the user menu on the top right of the page, choose "Pending Apps". At this page, staff can approve an app. Approving an app sends an automatic email to the author and doesn't require any additional work. If the jar is not satisfactory, it can be rejected. No automatic email is sent to the author if the jar is rejected. This is because rejections happen when a jar is malformed and require an individualized email to the author.

----
[Another source of App Store documentation](https://github.com/cytoscape/cytoscape/wiki/Cytoscape-App-Store#site-administration)
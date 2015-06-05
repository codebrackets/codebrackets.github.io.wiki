## Contents

- Debugging your JavaScript running on other domains.
- Running Custom JavaScript on other domains. (Include console approach and tell the execution of JS)
- Writing Front End Code dependent on API even if they are not in place.
- Debugging Cross Domain Ajax response
- Ensuring third party libraries do not block your website.
- Modifying and Blocking cookies on some Domain.
- Removing Iframe security headers.
- Tips and Tricks (Bookmarks, Block Time Killing Websites)

## Audience
This Article will be most beneficial to Web Developers using Google Chrome. Other readers can enjoy different techniques and the approaches they can use to solve similar issues.

## Article

A Web Developer spends more time with Browser than anything else on this planet. Web Developers often find themselves in a situation when they want more control over the sites being loaded in their favorite browser. Loading a web page in browser includes HTTP(s) request from the browser and corresponding HTTP(s) response from the web server. Having control over HTTP(s) request and response makes Web Developers more powerful and let them do what they want with the page.

In this article, I will be answering the following questions while explaining a relevant scenario.

1. How would you debug your javascript code running on some Customer's website ?
2. How can you run some Custom Javascript code on a webpage ?
3. How can you work on front end Code when APIs are not in place ?
4. How can you ensure the impact of slow (or no) loading of third party library on your webpage ?
5. How can you block a cookie for a particular domain ?
6. How can you bypass Iframe Security headers for a particular website ?

In the end, I will wrap up with some tricks I use everyday.

### Scenario 1: 
Suppose you created a script to Add Share buttons on a webpage. Users downloaded your javascript, hosted it on their server and included on their webpage. Consider your script is throwing some errors on a particular User website and you manage to have a fix ready for it. Since your script is running on other domain which obviously you can not control, how would you verify that your fix will run perfectly next time User performs the same steps (Download latest version, Host the latest and include on webpage).

### Solution 1: 
Redirect Url Approach: All you need is to redirect the url of script present on website with the url of script on your localhost where you made the fix.

Tools: There are many Browser Extensions using which you can redirect HTTP(s) Url.
Chrome: [Requestly](chrome.google.com/webstore/detail/requestly/mdnleldcmiljblolnjhpnblkcekpdkpa),
[Switcheroo Redirector](https://chrome.google.com/webstore/detail/switcheroo-redirector/cnmciclhnghalnpfhhleggldniplelbg?hl=en)

Example: Using Requestly Chrome Extension

![Requestly Redirect Url Example](http://codebrackets.github.io/resources/images/requestly_redirect_url_example.png)

Note: If you redirect a HTTPS script Url to HTTP Url on secure website then you need to enable to Mix 

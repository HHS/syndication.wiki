Publishing Content with SyndicationAdmin
============================================

What You’ll need
--------------------------------------------
- **An active “Publisher” account**

What is this? An admin of the syndication system can upgrade your existing storefront account to a “Publisher” account, or create a new publisher account for you. This means your account will be granted access to the syndicationAdmin application, and will also be given a set of API keys. These keys can be used by your CMS to automatically publish updates to our API.

- **A public-facing server & webpage**

Internal/intranet content will not work with Syndication

- **Syndication markup around your content**

There are many ways to do this, either with content types or templates in your CMS, or manually by editing the content directly. See examples in Appendix A. 

- **Some knowledge about the content you are publishing**

You should be able to supply tags, descriptions, and organization information as needed.

A note about Staging vs Production Environments
--------------------------------------------------
The HHS Digital Media Content Syndication Services make use of _**three different environments**_. 

- **Development** (http://ctacdev.com/...) - This is a private server operated by CTAC for daily testing of development efforts. If CTAC is working with you to resolve and issue, you might see mention of the Dev environment. 

- **Staging** (https://stage-xxxx.digitalmedia.hhs.gov) - This is the official HHS syndication staging server. It is a clone of production, usually about 2 weeks old. When a new release of the syndication system is being tested, this is the environment that is used. It is also available for customer/partner use, and we prefer you test new setups in this environment before moving to production. Please note that this server is volatile, it’s data is reset at least once a month, often every two weeks, and it will accumulate arbitrary test data in the mean time. Think of this environment as being disposable, and please do not plan to run live demos from this environment. If you have needs in this regard, please contact us and work with us directly, we can create environments for you if needed.

- **Production** (https://xxxx.digitalmedia.hhs.gov) - This is the public facing server that powers all the official syndication services, and is where publishers push their content when it’s ready for consumption by the general public.

The urls for these environments are similar, so _**please be aware of which environment you are working with**_!

Complete list of Staging and Production URLS
----------------------------------------------

### Stage
- **Storefront**: https://stage-digitalmedia.hhs.gov
- **API**: https://stage-api.digitalmedia.hhs.gov
- **Admin**: https://stage-syndicationadmin.digitalmedia.hhs.gov

### Production
- **Storefront**: https://digitalmedia.hhs.gov
- **API**: https://api.digitalmedia.hhs.gov
- **Admin**: https://syndicationadmin.digitalmedia.hhs.gov

Adding an HTML page to Syndication
---------------------------------------------
We’ll be using the HHS staging server for this example. You can request access to this by sending an email to syndicationadmin@hhs.gov.

1. Log in using your publisher credentials at https://stage-syndicationadmin.digitalmedia.hhs.gov
![image](images/Screenshot2016-03-1011.57.48.png)
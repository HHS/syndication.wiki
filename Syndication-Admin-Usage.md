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

2. Click on the Media/Htmls link
![image](images/Screenshot2016-03-1011.59.38.png)

3. Click “+ New”
![image](images/Screenshot2016-03-1012.02.11.png)

4. Fill in the metadata for your content. A name, source url, language, and source are required. A Description is strongly recommended. This step will use a CDC article as an example (see screenshot below). Several dates are required too, but these are filled in automatically for you and can be left with their default settings in virtually all cases. All other fields are optional, and their use is described in Appendix B.
![image](images/Screenshot2016-03-1012.08.00.png)

5. It is strongly recommended you use the “Verify URL” button before saving your content. This will run the content through a content extraction first-pass to ensure the URL is valid, the content is marked up, and it’s for you to verify the content extracted as expected.
![image](images/Screenshot2016-03-1012.20.00.png)

6. Click the “Create” button on the bottom of of the page to save your content. If there were errors, they should be highlighted in red and you will have the chance to correct them and try again, otherwise, you will see a page like that pictured below when the content is successfully added.
![image](images/Screenshot2016-03-1012.22.37.png)

7. Now you will want to add a few meta tags. The tagging system is a flat list of tags that support multiple languages and types. Pick your language and type, and then start typing the name of the tag you wish to add. If a tag by the same name is already in the system, it will popup and a suggest. Reuse existing tags whenever possible. Tags can be a single word or a short phrase. Avoid sentences and punctuation when tagging. If the tag you wish to use doesn’t exist, pausing a moment after typing will allow you to create a new tag. This new tag will be available for you to use again in the future. Click “Save Tags” when complete.
![image](images/Screenshot2016-03-1012.28.47.png)

8. The content is now available in the Syndication Storefront. You can find it’s storefront link listed with the other meta data, or see it on the main page at https://stage-digitalmedia.hhs.gov

Appendix A: Markup
--------------------------------------------
Syndication markup is simple and straightforward. It allows the system to identify the exact content that you would like to deliver and extract it from your page. It is a requirement of using the content syndication system at HHS. 

### Example 1: Single <div> markup
The markup exists in the form of a CSS class, and must be applied to a <div>. Other HTML elements are ignored. 

    <html>
    
    <head>
        <title>My Page for Syndication</title>
        <style>
            …
        </style>
    </head>
    
    <body>
        <div class=”navbar”>
            This is the navbar on the page with many links and organizational logos
        </div>
    
        <div class=”syndicate”>
            <div>
                This is the main content of the article and this represents the content I would like syndicate. It can contain all the normal html elements, however, inline styles and scripts will be stripped! Do not rely on css for readability.
            </div>
        </div>
    
        <div class=”footer”>
            This is the footer on the page with many more links and other organizational messages
        </div>
    </body>
    
    </html>
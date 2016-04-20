Unpublishing Syndicated Content
========================================

In the event that content needs to be removed from the storefront and/or the syndication API services, there is a simple process to follow. This document covers several use-cases involving content removal, and details the steps required to take quick action.

Prerequisites
----------------------------------------
- An active syndication publisher account
- The content you would like to work with must belong to your organization
  - Your publisher account must be associated with credentials used to create the content
- An internet connection with public access (not intranet)

Disabling (archiving) content
----------------------------------------
**Scenario**: Content that isn't ready for general release was accidentally published. Users of the storefront can see content that is either incomplete, incorrect, deprecated, or simply not ready for public consumption. You would like to make it invisible to the general public until such time that it's ready.

**Action Plan**:

1. Log into the SyndicationAdmin panel at [https://syndicationadmin.digitalmedia.hhs.gov](https://syndicationadmin.digitalmedia.hhs.gov) using your active publisher account.

2. Find the content in question using the Media/Search Media Items menu on the left side of the page. You can search by multiple criteria - id, title, or url work best. Click on the item once you find it to display its 'show' page

3. Click the 'Edit' button on the show page.

4. Uncheck the checkbox labeled 'Active' and then click update.

The content should now be invisible to the general public, both in the Storefront and the API, but it will continue to exist in the system, ready for reactivation at a later date.

**To reactivate**: Follow the same steps listed above, but check the 'Active' box instead, then click update.


Deleting (completely removing) content
----------------------------------------
**Scenario**: Content not intended for publishing (such as items from a staging environment, intranet, test items, erroneous publishes, etc...) has found its way into the storefront or api and needs to be removed completely. There will never be a time that this content should be available to the general public.

This should be used with great caution, and only when absolutely necessary, as anyone using this content will permanantly lose access to it once it is deleted.

**Action Plan**:

1. Log into the SyndicationAdmin panel at [https://syndicationadmin.digitalmedia.hhs.gov](https://syndicationadmin.digitalmedia.hhs.gov) using your active publisher account.

2. Find the content in question using the Media/Search Media Items menu on the left side of the page. You can search by multiple criteria - id, title, or url work best. Click on the item once you find it to display its 'show' page

3. Click the 'Delete' button on the show page. The system will prompt: "Are you sure you want to delete this Media Item?", Click OK.

The content should now be permanently deleted, **it cannot be undeleted**. If somehow an item was deleted in error, it can be re-published from the original source, but it will have a new syndication ID (same content, but different syndication record). Please note that **this will break the content** for anyone with existing embed code for this item.
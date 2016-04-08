API Services from HHS
===============================

Overview
-------------------------------

The HHS Digital Media Services (Syndication) API is the core of the content services framework at Health and Human Services. It is the engine that provides content to end point products (such as the FDA CTP Exchange Lab: https://digitalmedia.hhs.gov/tobacco), and it is the publishing hub for other federal partners to push their content to using Content Management System (CMS) plugins. 

The Syndication API is a ReSTful, JSON API designed around the whitehouse.gov API standards: https://github.com/WhiteHouse/api-standards. There were several core tenants we tried to follow when designing this API:

#### Simplicity
  - Follow traditional ReST principles, everything is a noun or an id
  - Minimize the number of HTTP codes - we use three: 200 (everything is ok), 400 (record wasn’t found, or bad request), 500 (unexpected server error)

#### Logicality
  - Everything in the API should pass the “say it out-loud test" - if it doesn’t make sense when you say it aloud, something is wrong
  - Group related things together (everything to do with media items are located under a “mediaItems” end point, don’t force the user to traverse some arcane web of relationships

#### Consistency: 
  - We do it the same way everywhere: lists are always represented by plural nouns, items are always represented by a noun followed by an id, ReST verbs are respected. 

#### Performance:
  - We use in-memory caching where ever possible to handle large volumes of traffic. Complex queries can be expensive, so minimizing the number of times that work must be done is vital

### Links
- Syndication API: [https://api.digitalmedia.hhs.gov](https://api.digitalmedia.hhs.gov)
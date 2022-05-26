This document will discuss the architecture of a relevancy algorithm for zings and beyond.

The more and more I look at this. The more and more I think that it is going to be necessary to use verti-go. verti-go will make it much easier to build these complex search algorithms because of the powerful json and golang templating capabilities. I don't think we can avoid this. Its a nice thought to be able to communciate directly with open search without a service layer but the template to achieve this advanced searching is going to be overwhelming to manage without breaking it up across multiple templates which is directly supported by verti-go. Also in verti-go it is possible to merge nested templates easily stacking queries. So verti-go needs to be connected to open search since it originally was implemented with bonsai but bonsai has been replaced by aws open search but up until now have not come back around to rewiring verti-go up to aws open search replacing the bonsai configuration. Hopefully that isn't to difficult.

The relevancy algorithm can also be generisized in a way that it can be used for any content. Perhaps even making it configurable somehow. We can definitely achieve this type of stuff using vert-go where as with just a search template in open search it would be much more difficult. 

The search could also be created in the browser however I think there are just way to many security risks keeping the seach open ended like that. Its far better to limit to input and control the search on the back-end.

https://github.com/verti-go/main

* Created issue to replace bonsai with aws open search

# Relevancy Categories

## Filters

  * hard and soft filtering
    * this will be different for different content
      * ads vs. zings, ad types have different fields etc.

## Topics

  * association / relationship - relative
    * zings can be directly related to content

## Originality

  * links
    * first of kind or one of many
      * first person talking about entity has priority over copiers or late to play actors

## Engagement

  * visits
    * reads
    * interacts
      * responds
      * rezing
  * flags
    * likes
    * reports
      * report types

## Influence

  * rollup enagagement / activity for individual user

## Intent
  * malicous
    * spammers
      * excessive reports/flags to and from perhaps
  * revenue / advert
  * spam
  * annoying

## Activity

* factored in users engagment and quality of engagement - not just span bots
* devaluation of content detected as spam with full transparency and arbitration process for false positives.

## Nobility

* status
  * kings message higher than peasant (an example)
  * special flags to promote content
    * could be paid or subscription feature with multiple tiers.
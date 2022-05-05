# Themes

* strike
* bolt
* lightning
* zebra
* stripped
* storm
* sky
* clouds
* rain [down] upon enemies
* weather
* down pour
* drench
* soak
* hail
* cylcone
* tornado
* snow
* hurricane
* typhoon
* weathering the storm
* drown
* rescue
* life raft
* wind
* blow
* tailwind
* lost at sea
* shipwreck
* wave
* tidal wave

Users that are MENTIONED caught up in the storm. What terminology can be used with that rather than mention? is that merely a theme / concept to be used in the design.

Is a STORM a thread of zings? - lol

Thread with large activity are more destructive storms than others.

Thread activity monitoring

Thread == Storm
Strike == Zing

People and topics get drenched and soaked. They also can be lit on fire and get out of control.

# Zing

http://localhost:4000/zingurus/zing/create/v1

URL patterns or aliases might come in handy.

* http://localhost:4000/zingurus/zing/create/v1
* http://localhost:4000/zingurus/zing/edit/v1/${id}
* http://localhost:4000/zingurus/zing/(edit|create)/v1/${id}

params like ${id} are already optional since they are not included in the url path at the moment. They are only referenced inside params. The matcher doesn't know anything about them right now.

Arg can be added to create response to existing zing.

http://localhost:4000/zingurus/zing/create/v1/bc9bbddc-6be1-4f03-8b20-a7730ac3d008

This populates the zing with respondToId using that value.

Now that we have data in open search with hierarchical data need to figure out the best way to generate a tree of that data or a flattened tree of all zings in a chain given a root zing id.

Not bad: https://spinscale.de/posts/2021-03-17-search-hierarchies-using-elasticsearch-path-hierarchy-tokenizer.html

I think the above works perfectly for the zing use case since hierarchies will not change. The path concept can be fullt leveraged to take advantage of optimized queries. We might not even need to it if we just show the children directly below the root in the furst place like twitter does. Than when someone eants to see the comments/zing respponses load in the next level when requested.

@todo: locations?
@todo schedule a zing with a start date - schedule.startDate [forms.datepicker]

# Profile (us?)

* /zingurus/profile/v1
* /zingurus/us/v1 - lol us 
* /zingurus/guru/v1 - lol us 
* /zingurus/us/v1/${username} - view page
* /zingurus/guru/v1/${username} - view page

Different profile types:
* us
* guru
Or are they completely different entities

This will be the profile page for a user. Will include avatar upload and banner upload All description / summary. Other social links, etc.

* avatar
* banner
* headline
* body
* links
  * social
     * either free form or static - tbd

Profiles are directly attached to a user. 
Can a profile be shared between users?

# Mentions

View of zings user has been mentioned / @ated.
Include DIREECT responses as well? - probably

Druid forms ref: https://github.com/ng-druid/platform/issues/252

# Feed

Most recent and relevant / higher weighted content from follows and possibly related zings (later date) - algo tbd

# Profiles

List of profiles to follow w/ search

# Tags


------------------------

# Journey

Sign up (is three an f word for this) - Free - free yourself from the others... lol
Follow
Feed

------

* roll - register
* rake?
* rescue - rescue zings by interacting with them
* rant / rave
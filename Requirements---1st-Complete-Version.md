# Table of Contents
1. [Abstract](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#abstract)
1. [Methodology](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#methodology)
1. [Requirements](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#requirements)
    1. [Services](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#services)
    1. [Events](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#events)
    1. [Members](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#members)
    1. [Guests](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version/_edit#guests)
    1. [Badges](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version/_edit#badges)
    1. [Member Communication](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#member-communication)
    1. [Currency](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#currency)
    1. [Community](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#community)
    1. [Search](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version#search)

# Abstract

The **1st Complete Version of Requirements** is a document created after the discussions on **Preliminary Requirements** to elicitate further requirements regarding the application. In this document, you will be able to see that expanded features are considered. Incorporating **Preliminary Requirements** and this document, I obtained a closer version to the final version of the requirements of the application.

The link of the **Preliminary Requirements** page is as follows 👇🏻

[https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Preliminary-Requirements](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Preliminary-Requirements)

# Methodology

Along with the document, the requirements are classified under the application components. In other terms, each requirement is presented under its related application component, such as Guest, Member, etc. Throughout the elicitation of the **1st Complete Version of Requirements**, I benefited from the **brainstorming** requirement elicitation method. I considered many concrete scenarios to think about the application flow, I detected the deficiencies.

# Requirements

As I mentioned above, the requirements are classified under the application components. Here, we begin to list them.

## Services

A Service is an object created by a community member to provide other community members.

1. Services shall have an owner, which is a member of the community.
1. Services categories' shall be created by the service category entries of members.
1. Services shall have a title.
1. Services shall have a location.
1. Services shall have a description.
1. Services shall have duration.
1. Duration of services shall be based on hours.
1. Services shall have a `weekly/monthly/yearly/one-time` repetition term.
1. Services shall have content.
1. Services shall have a participation limit.
1. Services shall have a rate.
1. Services searched but not found by members shall be displayed on a board to whole members.
1. When a service is canceled by its owner, credits paid by the participant members shall be refunded to them.
1. When a service is canceled by its owner, credits paid for the service to the owner shall be subtracted with the credit of service.
1. Cancelled services shall be able to be seen on the timeline with the status `canceled`.

## Events

1. Events shall not require any credits.
1. Events shall have a location.
1. Events shall have a title.
1. Events shall have a description.
1. Events shall have a start date.
1. Events shall have an end date.
1. Events shall have a `weekly/monthly/yearly/one-time` repetition term.
1. Events shall have participants.
1. Events shall have privacy options with options public/private.
1. Events shall have an optional participant limit.
1. Events shall have an optional `participant picking` option.
1. Owner of the event shall be able to `allow/deny` participation requests coming from members when the event's participant picking option is selected.
1. Events shall be able to be canceled by their owner.
1. Events shall have a rate.
1. Participant members of the event shall be notified when the event owner cancels the event.
1. Cancelled events shall be able to be seen on the timeline with the status `canceled`.

## Members

A Member is an object forming the community.

1. Members shall be real persons. 
1. Member having 50 hours to spend to take services shall be blocked to give service.
1. Members obtaining 12 hours consecutively shall be blocked to give service.
1. Members both having 50 hours and consecutively obtaining 12 hours have to take services at least 6 hours.
1. Members consecutively taking services 12 hours have to give service/services at least 6 hours.
1. Members shall have their first name.
1. Members shall have their last name.
1. Members shall have a mobile phone number.
1. Members shall have personal characteristics.
1. Members shall have a short bio.
1. Members shall have talents.
1. Members shall be able to follow each other.
1. Members shall be able to view the timeline of all events, in which there are public popular events and the events belonging to members they follow.
1. Members shall be notified of the upcoming events they participate in.
1. Members shall be able to follow each other.
1. Members shall be able to see their following and follower members.
1. Members shall have a page, on which their services are represented.
1. Members shall be able to see the events and services published by the members they follow in their feed. 
1. Members shall be able to register by email and password.
1. Members shall receive a verification email after registration.
1. Members shall be able to log in by email and password.
1. Members shall be able to rate the services they attended previously.
1. Members shall be able to comment on the services they attended previously.
1. Members shall have reputation points.
1. Members shall be able to vote for events they attended.
1. Members shall be able to vote for services they attended.
1. Members shall be able to comment for events they attended.
1. Members shall be able to comment for services they receive.
1. Members shall be able to vote for an event between scores 1 and 5.
1. After receiving a service, the member shall be asked for voting and comment.
1. After attending an event, the member shall be asked for voting and comment.
1. Voting for services members receive shall be optional.
1. Voting for events members attend shall be optional.
1. Commenting on services members receive shall be optional.
1. Commenting on events members attend shall be optional.
1. Reputation point of members shall be the average rate of all services and events a member owns.
1. Members shall be able to leave requests for services they could not find before.
1. Members shall be able to see not found services.
1. Members shall be able to be notified once a service they could not find has been created.
1. Members shall be able to send messages to each other via the application.
1. Members shall be able to send emails to each other via the application.

## Guests

1. Guests shall be able to see the most popular upcoming public events.
1. Guests shall not be able to see members participating in the events.
1. Guests shall not be able to attend public events accepting limited members.
1. Guests shall not be able to officially attend public events accepting unlimited people.
1. Guests shall be able to search for services, events, members, locations.
1. Guests shall see registration advice to the application.

## Badges

1. Badges shall consist of `Master Event Organizer`, `Great Mentor for Novices`, `Great Service Provider`.
1. `Master Event Organizer` badge shall be deserved after organizing 30+ events.
1. `Great Mentor for Novices` badge shall be deserved after taking 10+ services from novice members.
1. `Great Service Provider` badge shall be deserved after giving 30+ services and having reputation points 4/5.

## Currency

The currency of the community is `hour`. Members begin their journey in the community with an initial amount of this currency. During their journey in the community, they spend their hours when they take service and they earn hours when they provide a service.

1. A new member shall initially have 12 hours to take services.

## Community

The community consists of members, their services, and events. Mutually providing and taking services, members maintain their existence in the community.

1. Community system shall compensate the half amount of the service cost for members who attend a newcomer's first two services.

## Search

1. When a member searches by a keyword, the result shall consist of services, events, members related to the keyword.



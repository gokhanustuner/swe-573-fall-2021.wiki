# Table of Contents
1. [Abstract](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#abstract)
1. [Methodology](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#methodology)
1. [Requirements](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#requirements)
    1. [Services](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#services)
    1. [Events](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#events)
    1. [Members](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#members)
    1. [Member Communication](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#member-communication)
    1. [Currency](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#currency)
    1. [Community](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#community)
    1. [Search](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/_new#search)

# Abstract

The **1st Complete Version of Requirements** is a document created after the discussions on **Preliminary Requirements** to elicitate further requirements regarding the application. In this document, you will be able to see that expanded features considered. Incorporating **Preliminary Requirements** and this document, I obtained a closer version to the final version of requirements of the application.

The link of the **Preliminary Requirements** page is as follows 👇🏻

[https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Preliminary-Requirements](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Preliminary-Requirements)

# Methodology

Along the document, the requirements are classified under the application components. In other terms, each requirement is presented under its related application component, such as Guest, Member, etc.. Throughout the elicitation of the **1st Complete Version of Requirements**, I benefited from **brainstorming** requirement elicitation method. I considered many concrete scenarios to think about the application flow, I detected the deficiencies.

# Requirements

As I mentioned above, the requirements are classified under the application components. Here, we begin to list them.

## Services

A Service is an object created by a community member to provide other community members.

1. Services shall have owner, which is a member of the community.
1. Services categories' shall be created by the service category entries of members.
1. Services shall have title.
1. Services shall have location.
1. Services shall have description.
1. Services shall have duration.
1. Duration of services shall based on hours.
1. Services shall have `weekly/monthly/yearly/one-time` repetition term.
1. Services shall have content.
1. Services shall have participation limit.
1. Services shall have rate.
1. Services searched but not found by members shall be displayed on a board to whole members.

## Events

1. Events shall not require any credits.
1. Events shall have location.
1. Events shall have title.
1. Events shall have description.
1. Events shall have start date.
1. Events shall have end date.
1. Events shall have `weekly/monthly/yearly/one-time` repetition term.
1. Events shall have participants.
1. Events shall have privacy options with options public/private.
1. Events shall have optional participant limit.
1. Events shall have optional `participant picking` option.
1. Owner of the event shall be able to `allow/deny` participation requests coming from members when event's participant picking option selected.
1. Events shall be able to cancelled by its owner.
1. Events shall have rate
1. Participant members of the event shall be notified when event owner cancels the event.
1. Cancelled events shall be able to seen on the timeline with the status `cancelled`.

## Members

A Member is an object forming the community.

1. Members shall be real persons. 
1. Member having 50 hours to spend to take services shall be blocked to give service.
1. Members obtaining 12 hours consecutively shall be blocked to give service.
1. Members both having 50 hours and consecutively obtaining 12 hours have to take services at least 6 hours.
1. Members consecutively taking services 12 hours have to give service/services at least 6 hours.
1. Members shall have first name.
1. Members shall have last name.
1. Members shall have mobile phone number.
1. Members shall have personal characteristics.
1. Members shall have short bio.
1. Members shall have talents.
1. Members shall be able to follow each other.
1. Members shall be able to view timeline of all events, in which there are public popular events and the events belonging to members they follow.
1. Members shall be notified for the upcoming events they participate.
1. Members shall be able to follow each other.
1. Members shall be able to see their following and follower members.
1. Members shall have a page, in which their services are represented.
1. Members shall be able to see the events and services published by the members they follow in their feed. 
1. Members shall be able to register by their email and password.
1. Members shall receive verification email after registration.
1. Members shall be able to login by their email and password.
1. Members shall be able to rate the services they attended previously.
1. Members shall be able to comment the services they attended previously.
1. Members shall have reputation point.

## Member Communication

1. Members shall be able to send messages each other via the application.
1. Members shall be able to send emails each other via the application.

## Currency

The currency of the community is `hour`. Members begin their journey in the community with an initial amount of this currency. During their journey in the community, they spend their hours when they take a service and they earn hours when they provide a service.

1. A new member shall initially has 12 hours to take services.

## Community

The community consists of members, their services, and events. Mutually providing and taking services, members maintain their existence in the community.

1. Community system shall compensate the half amount of the service cost for members who attend a newcomers first two services.

## Search

1. When a member searches by a keyword, the result shall consist of services, events, members related with the keyword.



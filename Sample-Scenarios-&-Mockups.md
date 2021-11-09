# Table of Contents
1. [Abstract](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#abstract)
1. [Methodology](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#methodology)
1. [Scenarios](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#scenarios)
    1. [Guest Registration of Jessica Summers, A Novice Member](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#guest-registration-of-jessica-summers-a-novice-member)
        1. [Mockups](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#mockups)
    1. [Jessica Summers Become a Member and Participates In the Aaron Lambert's Halloween Party!](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#jessica-summers-become-a-member-and-participates-in-the-aaron-lamberts-halloween-party)
        1. [Mockups](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#mockups-1)
    1. [Jessica Summers Searches for an Event Requiring Event Organizer's Approval in New York and She Attends It](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#jessica-summers-searches-for-an-event-requiring-event-organizers-approval-in-new-york-and-she-attends-it)
        1. [Mockups](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Sample-Scenarios-&-Mockups#mockups-2)

# Abstract

The **Sample Scenarios** is a document created after the discussions on **Preliminary Requirements** to reveal the application's workflow as much as possible. In this document, you will be able to see sample scenarios with concrete characters trying to register to the application, offering services, attending events. Additionally, there are some design mockups relevant to scenarios. All scenarios are E2E scenarios targeting to complete a function of the application.

The link of the **Requirements 1st Complete Version** page is as follows 👇🏻

[https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version](https://github.com/gokhanustuner/swe-573-fall-2021/wiki/Requirements---1st-Complete-Version)

# Methodology

Along with the document, the scenarios are classified under the application functions. In other terms, each scenario is presented under its related application function, such as Registration, Offering Services, etc. Throughout the elicitation of the **1st Complete Version of Requirements**, I benefited from the **brainstorming** requirement elicitation method. I considered many concrete scenarios to think about the application flow, I detected the deficiencies.

# Scenarios

## Guest Registration of Jessica Summers, A Novice Member

1. Jessica Summers opens the app in her browser and she views the upcoming and the most popular public events.
1. About 10 seconds after she landed the app, Jessica Summers see a pop-up suggesting signing up, telling her she can benefit from the advantage of being a member of the community.
1. Jessica Summers feels a bit hesitant and she closes the pop-up.
1. One of the upcoming events attracts Jessica Summers' attention and she clicks on the "More Details" button to view further details and take further information regarding the event.
1. Jessica Summers enjoys the concept of the event. She takes a look into the event location and Bingo!!! The event is in London, and as you guess, Jessica Summers lives in London!
1. Jessica Summers additionally takes a look into the date and time of the event. As Jessica Summers is off on weekends, she is wishing that event is a weekend event. Yes! The event is on Saturday, 6th November 2021. The event starts at 01:00 PM; However, the end-time is unknown. This is not a big deal for Jessica, as she is already off on Sunday.
1. Allowed participants count section in the event's detail attracted Jessica Summers' attention. Max participant count is 150. Jessica immediately saw the "Available participants count" section nearby the "Allowed participants count" section. There are still 43 "Remaining participants" available. Attending the event does not entail the event creator's approval. It is expressed in the "Type of the attendance" section as "First come first serve".
1. Jessica Summers likes this event. She presses on the "Attend" button; however, she cannot. The same pop-up that she see after 10 seconds she landed the application first is shown to Jessica.
1. This time, Jessica determines to register the application. Jessica clicks on the "Sign up" button on the pop-up.
1. Jessica Summers is redirected to the Sign-Up page when she clicks on the "Sign Up" button.
1. On the Sign-Up page, there is a sign-up form consisting of first name, last name, short bio, talents, birthdate, and email.
1. Jessica Summers enters her information into these inputs and clicks the "Sign up" button.
1. Jessica signs up successfully and is redirected to her main feed.

### Mockups
![Main Feed](https://upload.wikimedia.org/wikipedia/commons/0/00/Community-Main-Feed-For-Guests.png)![Community Pop-Up 1 for Guests](https://upload.wikimedia.org/wikipedia/commons/5/5f/Community-Pop-Up-1-For-Guests.png)
![Community Event Detail Page for Guests](https://upload.wikimedia.org/wikipedia/commons/1/1d/Community-Event-Detail-Page-For-Guests.png)
![Community Pop-Up 2 for Guests](https://upload.wikimedia.org/wikipedia/commons/e/ed/Community-Pop-Up-2-For-Guests.png)
![Sign Up Form for Guests](https://upload.wikimedia.org/wikipedia/commons/9/92/Community-Sign-Up-Form-For-Guests.png)

## Jessica Summers Become a Member and Participates In the Aaron Lambert's Halloween Party!

1. After Jessica's signing up to the Community, she is redirected to the event detail that she attempted to participate in, but she could not
because she was not a member. She will try to attend again.
1. As the "Traditional Halloween Party in London" event is a "First come first serve" event, Jessica is directly accepted as a participant of the event once she clicks on the "Attend" button.
1. Since the "Traditional Halloween Party in London" is a public event with limited attendees, a pop-up containing a simple request from Jessica is shown to her. It simply says that "Since this is a public event with limited participants, please cancel your participation if you think that you will not be able to attend due to any reason to provide an effective participation availability for the members of Community."
1. Meanwhile, Aaron Lambert receives a notification telling Jessica Summers' attendance at the event. He wonders the details about her and takes a brief look at her member profile in Community.
1. In addition, Aaron Lambert checks the complete participants' list. He gets information regarding the people attending his event and the remaining participant count.
1. Jessica Summers checks her monthly timeline and she can see that the "Traditional Halloween Party in London" has been scheduled on her timeline.

### Mockups
_Will be shown here..._

## Jessica Summers Searches for an Event Requiring Event Organizer's Approval in New York and She Attends It
1. After Jessica Summers attended the "Traditional Halloween Party in London", she actively kept on employing the Community application. She has an upcoming excursion to New York that is related to her business. She, therefore, wanted to perform a location-based search on the application to find exclusive events accepting only members related to the event's concept as participants in terms of their talents and personal characteristics.
1. Jessica opens the main feed of the application and she starts to write "New York" into the search bar existing at the middle-top of the screen.
1. Jessica sees some suggestions containing locations, events containing the word New York or in the New York location, people around New York.
1. Jessica clicks on the New York under the location section and she is redirected to a screen that lists the events in New York.
1. She filters the events by type. She selects only the events requiring the event organizer's approval.

### Mockups
_Will be shown here..._
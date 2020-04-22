This document contains an itemized list with requirements for the
virtual conference's website. We should aim to have this website be
"templateable", so that others can re-use the format (even if we decide
to simply update it as we go). Please add ideas/suggestions to this
document as you see fit.

Requirements
------------

### Hosting

-   A good domain name\
    > Something general, not topic specific; e.g. "are you going to the
    > conf?" - "no, it's a VirCon on \[topic\]".

-   Webserver (external (hostgator, etc)? Or at one of our institutes?)\
    > \[photonic conference is using an institute website; pros:
    > infrastructure already exists, \'free\', cons: not robust to
    > changes of affiliations of the committee\]

### Content

-   Website sections (navigation)

    -   Home

        -   Brief intro to the project

        -   News-bar to the side that has updates/announcements

        -   Should announce a streaming location for non-registered
            > participants?

    -   Registration

        -   On-site form or other platform that provides email list,
            > other relevant info (statistics?)

        -   Should consider two kinds of registration: event-specific
            > and site-wide (for people who want to be alerted to future
            > conferences and/or be updated on progress with the more
            > general project). Not sure what is the best way to
            > implement this, but most websites have a check-box about
            > getting future updates after signing up for a one-time
            > event.

    -   Instructions

        -   For speakers

        -   For participants

        -   For moderators

        -   For session organizers (we'll add those at a later step)

    -   Programs

        -   For each program:

            -   Main page announcing the topic, date, invited speakers,
                > etc

            -   Conference-specific registration page

            -   Searchable attendee list/table, including institution
                > and tags for research areas and interests, link to
                > their presentation materials (if any)

            -   Archive (e.g. youtube video of conference talks)

    -   About (organizers, the 'mission', FAQ)

### Content management

To make sure the format is useable by others, we should consider using a
platform that most people are familiar with or that is easy to learn.
Candidates are:

-   Wordpress

-   Google Sites

-   Github?

Other examples
--------------

[[https://sites.usc.edu/pom/registration/]{.underline}](https://sites.usc.edu/pom/registration/)

[[https://atlasvirtualvisit.web.cern.ch]{.underline}](https://atlasvirtualvisit.web.cern.ch/)

As an example for the website content pertaining to only conferences
(not the details related to the conferences being online), a decent
example might be
[[https://www.spice.uni-mainz.de/]{.underline}](https://www.spice.uni-mainz.de/)
.

Initial website
---------------

We started a GitHub organization to host the website:

-   [[https://github.com/virtualconference]{.underline}](https://github.com/virtualconference)

-   [[https://virtualconference.github.io/]{.underline}](https://virtualconference.github.io/)

The organization has two repositories:

-   Virtualconference.github.io that holds the html files for the
    > website

-   Websitegenerator: the idea is to only modify this repository and run
    > the deploy.sh script such that the website is automatically
    > updated.

-   We will use the static website generator HUGO. This transform simple
    > markdown files into html files.

-   By running deploy.sh the website is automatically updated.

I (Xavi) have been trying to make small updates but I'm facing small
issues (Hugo version, git conflicts with existing files, etc.). Once we
figure out all this small bugs, it should be trivial to update the
content.

Minimum content for first conference
------------------------------------

As we are aiming to run a first attempt to the conference in the
near-term I suggest to start adding some important information about it
sooner rather than later. Together with Evert we thought about the
following minimum content:

-   Introduction: logo, description of the project, upcoming event

-   Registration: how to, participants limits, register for updates.

-   How-To: short description of what a virtual conference is + link to
    > instructions.\
    > Fully public, etc here; recorded, "code of conduct"/"rules of
    > participation"

-   Stay-in-touch (who are we + social media?)

Content such as "Rules of participation", "Description", "Copyright?"
will require a discussion on their own.

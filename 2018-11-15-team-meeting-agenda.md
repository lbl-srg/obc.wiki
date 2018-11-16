# Agenda for team meeting

Date: Nov. 15, 2018, 9:00-10:30 Pacific Time

Dial-in information: https://lbnl.zoom.us/my/mwetter

Or iPhone one-tap (US Toll):  +14086380968,6614042296# or +16465588656,6614042296#

Or Telephone:

    Dial: +1 408 638 0968 (US Toll) or +1 646 558 8656 (US Toll)
    Meeting ID: 661 404 2296
    International numbers: https://lbnl.zoom.us/zoomconference?m=_h5BuJ686mPy3rWEyKf4NROxLaeOV5J8

Or an H.323/SIP room system:

    H.323:
        162.255.37.11 (US West)
        162.255.36.11 (US East)
        221.122.88.195 (China)
        115.114.131.7 (India)
        213.19.144.110 (EMEA)
    Meeting ID: 661 404 2296

    SIP: 6614042296@zoomcrc.com

## Slides

Slides are posted at https://github.com/lbl-srg/obc/blob/master/meetings/2018-11-15-team/2018-11-15-obc-team-meeting.pdf

## Agenda

1. Upcoming deadlines (Michael, 10 min)
1. Verification of control sequences (Michael, 15 min)
1. Implementation of control sequences for primary systems (Milica, 10 min)
1. Case study (Milica, 10 min)
1. Commercialization plan (Phil, 30 min)
1. Next steps (5 min)

# Minutes

## Attendees

1. Michael Wetter, LBNL
1. Philip Haves, LBNL
1. Jianjun Hu, LBNL
1. Milica Grahovac, LBNL
1. Paul Ehrlich
1. Chris Monestier, Oracle
1. Jim Kelsey, kW Engineering
1. Jon Schoenfeld, Kodaro
1. Lyn Gomes kW Engineering
1. David Pritchard, ARUP
1. Paul Switenki, ARUP
1. Caleb Clough, ARUP
1. Steve Taylor, Taylor Engineering
1. Jay Santos, Facility Dynamics Engineering
1. Amy Shen, ARUP


## Upcoming deadlines (Michael, 10 min)

Explains the current status of deliverables.
We are in Q9, we finished Q7 deadline. Understaffed, but hiring.
Q8 and Q9 deliverables are under development.

## Verification of control sequences (Michael, 15 min)

Verification as a part of commissioning - we validate an example sequence recorded at LBNL.
Explains the steps performed in order to validate the sequence and points out
how this procedure could be implemented in the commissioning process in a real building.

## Implementation of control sequences for primary systems (Milica, 10 min)

Presents the current status of the implementation and the next steps.

## Case study (Milica, 10 min)

Presents on the primary plant selected for the study, the scope of the data obtained and the approach.

Validation coverage for the sequences depends on how much they differ from those implemented in the library
based on RP-1711. Steve responds that not too much should be different compared to RP-1711, less the WSE sequence, which was somewhat challenging to set up.

Discussion of the purpose of validation. Lyn: people just want to understand what is going on - they are likely to disable sequences, so whatever helps them understand the sequences more easily should in theory improve the operation. Michael: Would flagging up (faulty operation) help? Or would it be better to train the operator. Lyn: sandbox - give an opportunity to test values.


## Sequence translation tool (Michael, 5 min)

Michael presents slides: parsing graphics and language. The discussion on this develops later, after talking about commercialization plan.

## Commercialization plan (Phil, Paul, 30 min)

Paul Switenky provides the basics: State of industry, Benefits, Rollout plan -- targeting: engineers/designers, manufacturers/vendors, owners, utilities

Energy efficiency driven by controls - discussion. Paul S.: CEE, EPRI, regional EE organizations - they are involved with the state utility programs, Federal: DoD, GSA, Nat’l Labs can draw in utilities.
Discussion develops on potential further entities interested in the work.
Suggested to look at 3, 4 leading states that drive the adoption of energy efficiency and get upstream to reach organizations they work with.

Engineers/Designers:
Steve: Functional performance tests in the scope of G36. Suggests a RP to create those tests in CDL. These would be much higher level criteria (in comparison to tracking the control trajectory in real time), Steve suggests. In response, Michael suggest setting up a broader discussion on the type of functional tests, pass/fail criteria.
Identifying those would be a part of the potential research.
Chris: automatic conversion - brings up the cost benefits of such a tool. Lyn: warranty calls avoided incur significant savings. Michael asks about the percentage of controls allocated budget spent on correcting errors that show up in commissioning - Lyn: 20% - 30%, others suggest: 50% - 60%. Paul brings up semantic tagging as a great opportunity to sink cost as well.
David asks Michael about automated translation: Michael elaborates on various aspects of translation. Discussion continues on translation to Sedona, since open source. Michael elaborates on why a translation to one of the legacy languages would be preferable.

Phil to talk to Dave Robin.

## Next steps (5 min)

Phil to organize a meeting (~mid December) to plan for the ASHRAE meeting in mid January.

Milica to scope sequence differences in case study vs. OBC implementation package and reach out to team with any questions as needed.

Paul and Phil to initiate discussion on commercialization plan, start reaching out to utilities, owners, organizations.

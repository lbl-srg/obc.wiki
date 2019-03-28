# Meeting access

Date: March 27, 2019, 10:00-11:30 Pacific Time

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

# Slides

Slides are posted at https://github.com/lbl-srg/obc/blob/master/meetings/2019-03-27-team

# Agenda

* Primary sequence implementation and 2nd case study of office building in East Bay (20 min)
* Sequence translation and control verification (10 min)
* Update/discuss commercialization in general (30 min)
* Upcoming deadlines and time table (10 min)
* Plan for Haystack connect and June ASHRAE meeting (10 min) 
* Next steps (5 min)

## Attendees

1. Michael Wetter
1. Philip Haves
1. Jianjun Hu
1. Milica Grahovac
1. Antoine Gautier
1. Kun Zhang
1. Lisa Rivalin
1. Brent Eubanks
1. Mark Hydeman
1. Gerry Hamilton
1. Jay Santos
1. Paul Ehrlich
1. Rich Rockwood
1. David Pritchard
1. Caleb Clough
1. Paul Switenki
1. Aidan Parkinson
1. Amy Shen
1. Jim Kelsey

## Minutes

### Primary sequence implementation and 2nd case study of office building in East Bay (20 min)

Michael explains the difference in implementing 1711 compared to G36 (increased complexity). Details the configurations that the team is working on at the moment. The team focuses on making the sequences modular and flexible. Ongoing: integration of top level controller, sequence development, sequence review on a staging branch.

Antoine explains the current stage of the closed loop model implementation. 

### Sequence translation and control verification (10 min)

Jianjun presents the sequence translation tool that allows writing various types of documentation. It can be used as a bridge from Modelica to a commercial product line, to provide word output, to configure a control selection tool, create point lists.

Michael explains the next steps in developing the prototype translator with subcontractors. Discussion develops about various platforms and potential limitations

Mark suggest a data driven chiller model and will provide model documentation.

Antoine explains the time series comparison tool. It’s a C based software with a python implementation. Michael explains the use cases for the comparison tool. The external team initiates discussion on potential use cases. The tool can also be extended to allow stream data into it, Michael elaborates on how that could be constructed. 

Kun reviews the potential optimal start algorithms. Phil mentions the challenges of comparing to proprietary blocks.

### Project milestones

Michael announces the requested change in project scope and timeline (3rd case study is replaced with the update to the released G36 secondary sequences). Outlines the outstanding project tasks.

### Update/discuss commercialization in general (30 min)

Paul S. goes over the document the team developed. Seeks comment on the approach and how to reach out.

Discussion on how to moderate the technology transfer (team - G36 committee). Michael suggests an electronic implementation (in CDL) that links to the Guideline. There will be ongoing discussion on that.  

### Plan for Haystack connect and June ASHRAE meeting (10 min)

### Next steps (5 min)

Separate meeting on G36

Jim to see who would be testing the verification of controls as part of commissioning.








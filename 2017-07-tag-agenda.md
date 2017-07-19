# Agenda for Technical Advisory Group meeting

Participation at this meeting is by invitation only.

Date: July 19, 2017, 11am-1pm PDT

Slides are posted at https://github.com/lbl-srg/obc/tree/master/meetings/2017-07-tag

See below agenda for dial-in information.

# Agenda items

1. Status update: Upcoming deadlines, see https://github.com/lbl-srg/obc/wiki/2017-07-tag-next-steps
2. CDL: Need review and control vendor input.
3. G36 implementation: Need review.
4. Case study. Need a team member to identify building and contribute to study.
   For this case study, need to work on secondary system only.
   A small system in terms of number of control loops, and a small building would be best suited.
   The system should be well documented.
   We like to share results from the case study in the open literature (the building could be made anonymous if needed).
   (Primary system and facade will come later.)


# Draft Minutes

## Attendees

1. Michael Wetter
1. Paul Ehrlich
1. Steven Taylor
1. Philip Haves
1. Jianjun Hu
1. Milica Grahovac
1. Paul Switenski
1. Jay Santos
1. Brent Eubanks 
1. Gerry Hamilton
1. Marina Sofos
1. Jon Schoenfeld
1. Amir
1. Janie Page
1. KPERRIN

## CDL basic blocks library

### Expert Validation 

Team obtained feedback from ALC. Mark, Paul, and Brent offered to reach out for further feedback. The feedback is welcome in plain text and word format.

The team went back to this issue later in the meeting and discussed options for cases where the vendor control coding language has a) extra blocks, b) lacks our blocks. The team also suggested to discuss the above and the usage of C code for the execution with external experts. Workshop in August got set as a target for the meeting.

No further comments were received on the topic of basic blocks composed of other basic blocks.

### Conditional removal of blocks and inputs

Brent suggested a list of questions presented to the use, which essentially define the value of the boolean parameters that are used to turn certain features of the block on or off. He also suggested to avoid adding separate sequences. Paul agreed. Brent suggested to extend that functionality to include possibility of adding elements, such as humidifier, which are currently not a part of G36. This is likely related to the scoping issues discussed in the following section.

Discussion on how other control vendors retrieve the zone state signal: Information provided by several external project partners - The decision is usually deterministic, based on schedule (ALC).

### Discussion on numerical accuracy

CLD does not implement it. The team agreed that it is not necessary.

### Next steps

Collect feedback from control vendors on the scope of the CDL basic block library by September 15.

## Sequences implementation

### Expert validation

LBNL team requested validation and review on the level of atomic and composite sequences. The team discussed the best approach and agreed to organize a longer meeting for hands-on comparative review.

The team agreed to using G36 PPR1 as our reference version of the guideline. Brent emphasized that some of the sequences, e.g. minimal ventilation logic, might undergo significant changes.

### Scoping issues

The team agreed to organize a meeting with developers and key partners to obtain guidance on the scope of the G36 CDL library. Brent suggested Integral offices for the meeting and Jianjun offered to make a doodle for the meeting.

Deadlines: Mid September - release a first version of the library

## Follow-up items

### CDL scoping meeting

In August. The team agreed to identify suitable experts, ask for feedback, and organize a workshop.

### G36 sequences scoping meeting

In August. The team agreed to organize a workshop at Integral Group offices.

## Upcoming milestones

### Performance assessment

The team needs to identify a suitable real building for a case study, ideally multizone. Potential sources: Steve mentioned Research project 1747 (E+ and Contam). Phil offered to contact Joe Zhou.

### First release of the library - Mid September

# Web conference information

Join from PC, Mac, Linux, iOS or Android: https://lbnl.zoom.us/j/6614042296

Or Telephone:

Dial: +1 408 638 0968 (US Toll) or +1 646 558 8656 (US Toll)

Meeting ID: 661 404 2296

International numbers available: https://lbnl.zoom.us/zoomconference?m=_h5BuJ686mPy3rWEyKf4NROxLaeOV5J8

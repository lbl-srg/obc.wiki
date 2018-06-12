# Agenda for Charrette 

Participation at this meeting is by invitation only.

Date: June 11, 2018

Location: [Arup SF Office - 560 Mission, Suite 700, San Francisco, CA  94105, Yosemite Conference Room](https://goo.gl/maps/x5aZMYUyaPQ2)

Slides are posted at https://github.com/lbl-srg/obc/blob/master/meetings/2018-06-11-charrette/obc_overview.pdf

See below agenda for dial-in information.

<table class="table_with_header">
  <thead>
  <th>Time</th>
  <th>Whole Group</th>
  <th>Performance Group</th>
  <th>Additional Functionality Group</th>
  </thead>
<tr valign="top">
  <td> 8:45 </td>
  <td> Coffee and Pastries </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">
  <td> 9:00 </td>
  <td> Introductions/Welcome </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">
  <td> 9:10 </td>
  <td> Overview of OBC and challenges </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">
  <td> 9:55 </td>
  <td> Breakout to performance analysis and specification groups </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">
  <td> 10:00 </td>
  <td> </td>
  <td> Detailed problem statement </td>
  <td> Detailed problem statement </td>
</tr>
<tr valign="top">
  <td> 10:10 </td>
  <td> </td>
  <td> Current analysis practice</td>
  <td> Content requirements </td>
</tr>
<tr valign="top">
  <td> 10:20 </td>
  <td> </td>
  <td> LBNL team 'straw man' </td>
  <td> Sources for content </td>
</tr>
<tr valign="top">
  <td> 10:30 </td>
  <td> </td>
  <td> Input from practitioners </td>
  <td> Can content be separated from systems/sequences? </td>
</tr>  
<tr valign="top">  
  <td> 11:00 </td>
  <td> Break </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">  
  <td> 11:10 </td>
  <td> Report back from specifications group </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">
  <td> 11:30 </td>
  <td> Report back from performance analysis group </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">  
  <td> 11:50 </td>
  <td> Next steps </td>
  <td> </td>
  <td> </td>
</tr>
<tr valign="top">  
  <td> 12:00 </td>
  <td> End </td>
  <td> </td>
  <td> </td>
</tr>
</table>

<h2>Web conference information</h2>

<h3>Performance group</h3>
<pre>
https://lbnl.zoom.us/j/750693921 

1 669 900 6833 or +1 646 558 8656 
    Meeting ID: 750 693 921
    International numbers available: https://zoom.us/u/oRJSpnOD 
</pre>
<h3>Additional functionality group</h3>
<pre>
https://lbnl.zoom.us/j/6614042296

Or iPhone one-tap :
US: +16465588656,,6614042296# or +16699006833,,6614042296# 
Or Telephone:
Dial(for higher quality, dial a number based on your current location): 
US: +1 646 558 8656 or +1 669 900 6833 
Meeting ID: 661 404 2296
International numbers available: https://zoom.us/u/w8m8F
</pre>

## Minutes

## Attendees

1. David Pritchard, Arup
1. Rick Stehmeyer, CxAssociates
1. Karen Perrin, CEC
1. Marina Sofos, DOE
1. Amir Roth, DOE
1. Brent Eubanks	, Carbon Lighthouse
1. Allan Daly, Brightbox
1. Erik Dyrr, Guttmann & Blaevoet
1. Erik Kolderup, Kolderup Consulting
1. Jason Kirkpatrick, Interface
1. Mark Hydeman, Google
1. Neil Bulger, Integral
1. Steve Taylor, Taylor Engineering
1. Jianjun Hu, LBNL
1. Milica Grahovac, LBNL
1. Brian Turner, Operational Technology Integrators
1. Jay Santos, Facility Dynamics Engineering
1. Paul Erlich, PNNL
1. Paul Switenki	, Arup
1. Annie Mroz, Integral
1. John McDonald, Integral
1. Jim Kelsey, KW
1. Kevin Li, Sunbelt Controls
1. Santosh Philip, Loisos+Ubbelohde
1. Philip Haves, LBNL
1. Michael Wetter, LBNL

## Intro

Michael introduces the content and the intent of the meeting, which is to present current status of the OBC project and obtain feedback.

Philip and Paul introduce the intended breakout into two groups: performance and design group.

## OBC Overview

Philip presents goals, objectives, framework, challenges and the stakeholder structure of OBC.

Michael presents the envisioned workflow for controls design, implementation, testing and commissioning. Describes CDL as a vendor independent open source language for expressing, rendering and documenting  control sequences. Allan inquires about aggregating blocks into complex blocks and additional subroutines. Michael explains that the latter currently is not allowed, whereas complex blocks are a suggested practice.

Michael shows an example G36 sequence implemented and documented using CDL. He also explains the position of OBC in DOE’s strategy to rearchitect building simulation tools - presents SOEP. The next example is last year’s multizone VAV G36 control sequence case study performed on a simulated multizone building, with the major finding that an upgrade of the control strategy may, with no additional equipment cost, significantly reduce the energy use. Michael also explains the benefits of having such complex sequences (as G36 sequences tend to be), which allow for energy savings, prepackaged as blocks. As a conclusion and a transition to work in groups, Michael presents a high level process flow diagram (mechanical designer, control provider, commissioning agent).  

## Performance Group (Content Group)

Phil introduces the open questions in the field of building energy/controls modeling and simulation:
 - Who uses energy models? Which software is being used, at which stage (design, commissioning, retrofits, operation and maintenance)? Are control sequences being modeled?

The discussion touched upon the following items (see below for details):

- conventional buildings
- lots of potential lies in retrofits
- model complexity
- simulation time
- level of detail (utilization stage)
- modeling for loop control
- current practice includes 3 models - load, system design and a separate code compliance model

Allan emphasizes that most buildings are conventional/average (refers to equipment and sequences implemented).

Erik K talks about retrofits - most of the savings are related to sequence and equipment savings (e.g. different fan curve). Allan talks about increasingly complex models during design. E.g. how does a piece of equipment improve the performance in reference to the baseline equipment, under the same building load. Allan points out the simulation time. Erik brings up the issue with the lack of pressure variable in currently available models. Steve's view is that modeling is not needed for loop control. He explains that 90% of savings potential can be identified with methods more rudimentary and much faster than simulation, while the time spent on the last 10% (simulation level of detail) can be costly. Steve talks about a need to create 3 models during design: a load model, a separate model to satisfy Title 24, and the energy model for the equipment design. He mentions how user behavior models tend to be too complex. In terms of design, the practitioners tend to use the 60.1 floor plan, rather than the baseline load shapes. Steve: DC 62 compliance - realistic schedule with randomness.  Steve: logic that is flexible that will fix itself (mg - what kind of rules do we give it). Running scenarios (Neil)? As an answer, Steve talks about optimization.  Sizing issues. Energy model validation. Erik talk about using modeling more to demonstrate scenarios than to come to an optimum. 

Phil talked about “the rest of the industry”, sequences that are not out of a box… Santosh: no need for detailed loop operation. Steve: what is a gist of the sequence. Allan - some kind of specs model - validate the intuitive design. How does that work if you go into the new territory? 

Neil - meter base incentives. Regression models. 


My takes: 
Verification tests: single point - a changes, does b change, rather than full trajectory. 
Faster models - point out what measure carries the most savings
Retrofits vs. new design.

## Content Group

{add content}

## Conclusion/Reporting back

Mark about ASHRAE: dry side sequences 3rd public review got voted out for publication. 

Design group:
Paul: steps needed on the design side: develop and manage a library of sequences, G36 or other. Black box sequences (e.g. optimal start)
Findings:
- Improve performance, risk management
- English language description
- Sequence modification
- Dealing with parameters
- Black box (DR, optimal start, trend logging
- Workflow with CDL preconfigured sequences

Phil reports from the performance group:
- Local loop simulation
- Conventional buildings - decrease design and commissioning effort
- Simulation as a tool to inform the design - the role of control simulation: ability to compare different sequences

Brent - make the controls tool such that with a few multiple choice selections the design engineer can put together the control program.
Paul - how do bits and pieces of the tool get adopted over time - how does the industry move
Jim suggests that the sequences should be tested on real buildings 
Allan - Unit (before deployment) and integration (in real physical systems) testing


## Follow-up items

Participant feedback
Case study 
TAG in a few months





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

- conventional buildings (bulk of new construction)
- lots of potential lies in retrofits
- model complexity
- simulation time
- level of detail (utilization stage)
- modeling for loop control?
- current practice includes 3 models - load, system design and a separate code compliance model
- approach to load modeling
- self-fixing logic
- scenario runs and presenting optimal solutions to customers
- energy model validation
- control sequence model validation - current practice
- new interest in energy models due to metering based incentives
- where do the savings come from?

Allan emphasizes that most buildings are conventional/average (refers to equipment and sequences implemented).

Erik K talks about retrofits - most of the savings are related to sequence and equipment savings (e.g. different fan curve). Allan talks about increasingly complex models during design. E.g. how does a piece of equipment improve the performance in reference to the baseline equipment, under the same building load. Allan points out the simulation time. Erik brings up the issue with the lack of pressure variable in currently available models. Steve's view is that modeling is not needed for loop control. He explains that 90% of savings potential can be identified with methods more rudimentary and much faster than simulation, while the time spent on the last 10% (simulation level of detail) can be costly. Steve talks about a need to create 3 models during design: a load model, a separate model to satisfy Title 24, and the energy model for the equipment design. He mentions how user behavior models tend to be too complex. In terms of design, the practitioners tend to use the 60.1 floor plan, rather than the baseline load shapes. He adds that it would be great to have logic able to fix itself. Neil and Erik bring up the ability to run scenarios using simulation. In response, Steve talks about optimization. Discussion continues on sizing and energy model validation.

Philip H talks about “the rest of the industry” sequences that are not out of a box. Philip S also states that there is no need for detailed loop simulation and Steve adds that the validation tests need to capture only "a gist of the sequence". Allan brings up some kind of specs model - to help validate the intuitive design, especially in the new territory.

Neil mentions future need for models due to meter based incentives - maybe regression models.

## Content Group

The key feedback from the content group is summarized as follows:

CDL need to allow for "hooks" that enable obtaining external data, such as
price signals from a web server.

There should be training to allow others to develop control libraries.

There should be a site that hosts control sequence libraries.

Many mechanical engineers cannot edit or create control block diagrams, or implement sequences
in general. Therefore, CDL should allow a mechanical engineer to overwrite the English language documentation,
and then CDL should flag that the corresponding block diagram is no longer consistent with the
English language. A control provider can then implement the block diagram for this part
of the sequence.

English language is critical for contractual purposes, at least during a transition period.
As insurance companies need to sign of on the work, and hence it cannot be experimental.

CDL need to specify what happens in non-normal events, e.g., no power, fire alarm, and who is notified (PI, building engineer, ...). Some sequences for non-normal events are hardwired, some software, but they need to be documented. Examples include

- Alarm processing
- Optimum start
- Time schedules.

For hardwired sequences, may be able to flag which blocks have a mechanical equivalent.

Provide standard blocks for special functions such as optimal start up. Provide blocks
with math implementation so vendors can implement it.

Control spec builder and Eikon Builder is often not used by control engineer if changes are needed. Control implementer often starts with implementation from other projects
as this is faster.

Instantiating a CDL sequence should be done through a check-box driven sequence selector.

## Conclusion/Reporting back from both groups

Mark updates on ASHRAE G36: dry side sequences 3rd public review got voted out for publication.

Design group:
Paul talks about steps needed on the design side: develop and manage a library of sequences, G36 and non-G36 sequences, and an approach to black box sequences (e.g. optimal start).

Topics:
- improved performance
- risk management
- English language description
- approach to sequence modification
- exposing parameters to users
- black box algorithms (demand response, optimal start, trend logging)
- workflow with CDL preconfigured sequences

Phil reports from the performance group:
- opinions on local loop simulation
- conventional buildings - decrease design and commissioning effort
- simulation as a tool to inform the design - the role of control simulation: ability to compare performance of different sequences

Comments:
Brent - make the controls tool such that with a few multiple choice selections the design engineer can put together the control program.
Paul - on the issue of how bits and pieces of the tool get adopted over time
Jim - suggests that the sequences should be tested on real buildings
Allan - Unit (before deployment) and integration (in real physical systems) testing

## Follow-up items

Participant feedback

Case study (Oracle)

TAG in a few months

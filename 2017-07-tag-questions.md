# Questions to TAG

## Sequence implementation

OperationModeSelection has inputs such as heating set point.
How should we deal with controls of systems that have no heating,
such as in Miami. Should

* the inputs be left, and users asked to provide a value
  (such as 0 degC for heating set point if there is no heating),
* should the inputs be removed based on a boolean parameter such as `haveHeating`, or
* should we have a separate sequence, one with heating and cooling,
  one with cooling only, and one with heating only.

How do control blocks such as for optimal start-up
retrieve a signal for when the building
switches next from unoccupied to occupied mode?

## CDL

How are operation such as the one below implemented in control systems such as Eikon?

```modelica
   parameter Real pRel(unit="Pa") = 50 "Static pressure difference at damper";

   CDL.Logical.Hysteresis hys(
     uLow  = pRel-25,
     uHigh = pRel+25) "Hysteresis for fan control";
```

We need a contact from control provider to get feedback on the [model of computation](http://obc.lbl.gov/specification/cdl.html#model-of-computation).

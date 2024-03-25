_Q: The return values that are part of an Alarm Issue message, are they sent as well, when the alarm is sent to inform of an acknowledge or suspend state change? Lets say the user suspends alarm A0008, which has a single parameter named "timeplan"._

_Is this parameter sent along, even though this is alarm is not currently active? And what if there are multiple errors. Let's say that there are multiple detector errors, are they treated as a single alarm?_

_If we set up a scenario, where there are 3 detector errors, for example (A0301) and the user acknowledges this alarm. What should be filled into the return-values when the alarm is then sent back as a reply to the acknowledge-message? If anything should be filled in at all? Are return values only used when the alarm is an "Issue"?_
   
A: It's required to include the return values, regardless whether the alarm is inactive, suspended or acknowledged. If no relevant data can be sent, e.g. when the alarm goes inactive; just send an empty string.
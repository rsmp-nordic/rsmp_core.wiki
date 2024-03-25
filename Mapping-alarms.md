_Q: Alarms, A0001 for example, are rather generic in the common SUL. _

_In the A0001, we have 4 different alarms that would map to that particular alarm for example. How do we differentiate what kind of hardware error is returned?_

_The alarm-code-ID and external code ID maps to a single alarm, the A0001. In what part of the Alarm-Issue message would I describe that this specific hardware error is an IO-missing alarm for example? Or a Group missing?_

_Is the External code ID supposed to be a differentiator within a single alarm-group?_

_For example, A0001 would have external code IDs 1,2,3 and 4 to differentiate between 4 distinct types of hardware errors?_

A: The SXL is designed to as generic as possible in order to support different manufacturers. This also means that a mapping needs to be done between the SUL specific alarm codes (A0001, A0002, etc.) and each manufacturers own internal alarm codes. In most cases this means that many internal alarms codes needs to translated in to a single alarm (e.g. A0001), just as you've described. To deal with this mapping and to differentiate alarms is something that the RSMP interface needs to support.

As an extra information we added "externalAlarmCodeId" which is the manufacturers own internal alarm code. The contens of "externalAlarmCodeId" can be variable for a single alarm code (e.g. AL001) depending of which internal alarm that was activated.
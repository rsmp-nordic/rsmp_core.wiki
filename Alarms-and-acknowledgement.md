_Q: As the alarms work in a hand-shaking manner, (send, get acknowledge, send again, with ack=true) it poses some concerns regarding the interruption of the connection to the server._

_Let's say a couple of alarms are raised, and they are sent. The server then dies, before it can send any acknowledge messages. Then the controller dies because of a power out._

_Should the alarms be able to survive this power out? That is, when the controller boots up again, it loads all "un-acknowledged alarms" and continues to wait for acknowledgements on them. Or do we simply throw away alarms on startup, and simply send out the current alarms that are active?_
  
A: (RSMP <3.1.4) When the controller boots up and communication is restored; the controller sends all active and blocked alarms to the server. The messages that wasn't sent is interpreted by the supervision system as non-active and non-blocked. Using the principle; the status of all alarms should be known to the supervision system.  
  
The controller doesn't need to wait for alarm acknowledgements; only the standard message acknowledgments.

But to answer your question: Yes, the controller should store which alarms are acknowledged and which aren't during reboots.
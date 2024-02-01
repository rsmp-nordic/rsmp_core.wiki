_Q: What is the policy for when a client does not receive an message acknowledge?_

A: Starting with RSMP 3.1.4 is it specified in section 5.1.5 to treat a missing MessageAck as a communication disruption and force a disconnection and reconnection.
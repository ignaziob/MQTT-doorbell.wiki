== preliminary ==

* Installation of the MTTQ broker<br>
`$ Sudo pip3 install paho-mqtt`<br>

* the module publish_topic.py connects to CloudMQTT, and publish a ring event, topic is: “bell”. 
==> def publish_msg(topic="dummy",msg="dummy")
==> main() The message is contained in the first argument.<br>
Example: <br>
`$ python publish_bell_ring.py "cuceglio, 12"`<br>


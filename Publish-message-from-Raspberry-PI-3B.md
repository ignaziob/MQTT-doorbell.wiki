== preliminary ==<br>
The Raspberry 3B+ sub-project consist of:
1. installation of the MQTT broker
2. design of the electrical interface between the existing pushbutton and the GPIO input
3. interrupt routing to read the status of the pushbutton
4. button debounce
5. publish the message, under the topic "bell", enriched with the location and the timestamp 

***


* Installation of the MTTQ broker<br>
`$ Sudo pip3 install paho-mqtt`<br>

Debounce button:
the debounce of the button use a built in function, based on 300ms from the detection of a rising edge. The function fails because rising edges may happen also at the release of the button. 
Resolution based on the addition of a verification of status after 0.1s of the debouncing: if status is HIGH, we're right after the debounched 
Electrical contacts in mechanical pushbutton switches often make and break contact several times when the button is first pushed. A debouncing circuit removes the resulting ripple signal, and provides a clean transition at its output (1)
 
* the module publish_topic.py connects to CloudMQTT, and publish a ring event, topic is: “bell”. 
==> def publish_msg(topic="dummy",msg="dummy")
==> main() The message is contained in the first argument.<br>
Example: <br>
`$ python publish_bell_ring.py "cuceglio, 12"`<br>


(1) Maxim integrated - Glossary Term:  [debounce](https://www.maximintegrated.com/en/glossary/definitions.mvp/term/debounce/gpk/82)<br>
(2) Maxim integrated - Pseudo code that illustrates [a software-debounce routine](https://www.maximintegrated.com/en/app-notes/index.mvp/id/287)



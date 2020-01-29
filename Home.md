<h2>About the Solution...</h2>

<h6>the tablet...</h6>
I got a 7-inch tablet, which was practically new and it had an acceptable size, so it could fit about a maximum of four photographs (big size).

<h6>WhatsApp on a tablet without SIM card?</h6>
<p>On the date when the application was created (somewhere between August and September 2018), there was only WhatsApp For Business (W4B) avaliable for my device, however, it is possible to assign the home phone to a WhatsApp account.</p>

<p>The tablet I set up, had a list of contacts installed by the android operating system itself, so I had to enter the contacts of the people I want to appear in my app so that then WhatApp app could pick them up.</p>
<p>When creating an account with the home phone number, the option I chose to get the activation code, was to receive a call to the phone from home, with a lady dictating the numbers that I had to insert into the tablet to activate the account.</p>
<p>It only makes sense to move on to the application after confirming that everything is operational with WhatsApp 4 Business and that we have already managed to make the calls.</p>

<p>It's pretended to use our application to make calls through WhatsApp 4 Business. I mention the "4 Business" several times because there are differences for the normal WhatsApp app, namely on the part of the code I say we could use the variable **mimeString**:</p>

On WhatsApp would be:
```
String mimeString = "vnd.android.cursor.item/vnd.com.whatsapp.voip.call";
```
On WhatsApp 4 Business  will be:
```
String mimeString = "vnd.android.cursor.item/vnd.com.whatsapp.w4b.voip.call"
```

In intent (further down):
```
intent.setPackage("com.whatsapp.w4b");
```

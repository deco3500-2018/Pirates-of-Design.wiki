Our prototype is divided into 3 users which are patient, GP, and specialist (physician).
The interactive prototype is available in website which purposed for GP and physician.
The digital mobile prototype is available for patient.

## TL;DR
* GP Interactive prototype could be found in [this website link](http://easyreferral.herokuapp.com/gp) (http://easyreferral.herokuapp.com/gp)
* Physician Interactive prototype could be found in [this website link](http://easyreferral.herokuapp.com/physician) (http://easyreferral.herokuapp.com/physician)
* Patient Digital Prototype could be found in [this website link](https://marvelapp.com/a2g4b81/screen/49259774) (https://marvelapp.com/a2g4b81/screen/49259774)

In this page, we will discuss on every page of our prototypes (Website Interactive Prototype & Mobile Digital Prototype)

# GP

## Create Referral

![](https://i.imgur.com/sBrnR9e.jpg)

Link: http://easyreferral.herokuapp.com/gp/referral

Creating referral is our project main task flow where GP is able to create the referral based on the patient condition. This referral is made when GP is doing consultation with the patient. GP could access the above link and create referral from the website. The website could be accessed by GP only.

### Step 1
Step one from creating referral is to set range of dates that the patient comfortable with. GP only has to select on the tables and a pop up window will show up that asking for events name, description, start date, and end date. After GP fill the form, GP could click on add events that is located in the pop up window.

### Step 2
After GP click the add events button, it will redirect the user to the next step which is to choose nearest physician. The system will load the nearest physician and GP just have to choose on the physician. After clicking on the physician card, the interface will show chosen physician on the right side of the container. GP choosing physician is based on his/her preference and also patient preference of cost, location, etc. After both GP and patient are agreeing with the chosen physician, the website will redirect the user to the step 3.

### Step 3
The last step is to fill the form for patient information and referral detail such as name and description. At this stage, our website still not provide the patient ID. Thus, GP has to register every patient by filling their name, address, phone number, and DOB. GP also has to fill the referral title, description and urgency level. If all the required information filled, the website should be successfully registered the referral and patient.

## History
Link: http://easyreferral.herokuapp.com/gp/history

![](https://i.imgur.com/vA9OLfl.jpg)

After registering a referral, GP could see the referral list in this page. The information that displayed in the page should be the same with the referral that is registered with the process above. In this page, GP is offered two option which is the latest referral section and all listed referrals. Latest referral section is a fast way for GP to choose the latest referral built. All listed referrals will redirect the user to another page.

***

### Referral Detail

![](https://i.imgur.com/JUn0iwf.jpg)

Link: http://easyreferral.herokuapp.com/gp/referral/5bcc1ae49a9cbe0015339c49

Link layout: easyreferral.herokuapp.com/gp/referral/[:ref-id]

The referral details contain all details from patient, GP, physician sides that relate to the referral. It also includes the referral title, urgency level, and its description. From this detail, GP could see which patient and physician does the referral linked to. Moreover, from the detail page, GP could see button that will redirect them to the chat page that is based on this referral. 

***

### Chat

![](https://i.imgur.com/UJ2ar3p.jpg)

Link: https://easyreferral.herokuapp.com/chat/5bcc1ae49a9cbe0015339c49

Link layout: easyreferral.herokuapp.com/chat/[:ref-id]

The chat page in this system is divided by referral id. Therefore, each referral has its own chat forum. This decision is made because our group want to make sure GP and Physician could see their chat record easier. The chat page is live and could be used by now in this interactive prototype.

***

### All listed referrals

![](https://i.imgur.com/mtTrma7.jpg)

Link: http://easyreferral.herokuapp.com/gp/history-all

***

## Profile

![](https://i.imgur.com/W1NSs1A.jpg)

Link: http://easyreferral.herokuapp.com/gp/profile

***

# Physician

## Schedule

![](https://i.imgur.com/eV3oqB8.jpg)

Link: http://easyreferral.herokuapp.com/physician/schedule

### Add Schedule
Link: http://easyreferral.herokuapp.com/physician/schedule

***

## Referral

![](https://i.imgur.com/Nc7eA4y.jpg)

Link: http://easyreferral.herokuapp.com/physician/referral

***

### Waiting for approval detail

![](https://i.imgur.com/frVmwiv.jpg)

Link: http://easyreferral.herokuapp.com/physician/referral-wait/5bd03428cde9320015539793

Link layout: easyreferral.herokuapp.com/physician/referral-wait/[:ref-id]

### Confirming the appointment/referral
Link: http://easyreferral.herokuapp.com/physician/referral-wait/5bd03428cde9320015539793

Link layout: easyreferral.herokuapp.com/physician/referral-wait/[:ref-id]

***

### Agreed appointment detail

![](https://i.imgur.com/MeffCeO.jpg)

Link: http://easyreferral.herokuapp.com/physician/referral/5bcc1b889a9cbe0015339c4b

Link layout: easyreferral.herokuapp.com/physician/referral/[:ref-id]

***

### All listed referrals

![](https://i.imgur.com/LtrD0v5.jpg)

Link: http://easyreferral.herokuapp.com/physician/all-referral

***

### Chat

![](https://i.imgur.com/UJ2ar3p.jpg)

Link: https://easyreferral.herokuapp.com/chat/5bcc1ae49a9cbe0015339c49

Link layout: easyreferral.herokuapp.com/chat/[:id]

***

## Profile 

![](https://i.imgur.com/gN2FuXL.jpg)

Link: http://easyreferral.herokuapp.com/physician/profile

***

# Patient

![](https://i.imgur.com/6Ua6n8e.jpg)
![](https://i.imgur.com/WVLk8Qe.jpg)

## Referral
Link: https://marvelapp.com/a2g4b81/screen/49259774

***

### Referral Detail
Link: https://marvelapp.com/a2g4b81/screen/49259773

***

### Referral Schedule
Link: https://marvelapp.com/a2g4b81/screen/49259776

***

## Notification
Link: https://marvelapp.com/a2g4b81/screen/49259775

***

## Profile
Link: https://marvelapp.com/a2g4b81/screen/49259778

## Settings
Link: https://marvelapp.com/a2g4b81/screen/49259777
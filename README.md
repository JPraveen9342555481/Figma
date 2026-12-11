# Ex09 Event Registration Web Application
# Date: 11.12.2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
## Html code:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event-and" ><div class="event-overview" ><div class="div" ><div class="event-category" ><div class="event-bullet" ></div>
<p class="THE-CREATIVE" >THE CREATIVE GATHERING&nbsp;&nbsp; /&nbsp;&nbsp; VOL. 01</p></div>
<div class="go-offline-get" >Go offline.<br/>Get inspired.</div>
<p class="a-one-day-gathering" >A one-day gathering for curious people who make things.<br/>Come for the talks and workshops, stay for the conversations.</p></div>
<div class="offline-event" ><img class="parametric-rosette" src="img/parametric-rosette-and-registration-marks.svg" />
<div class="poster-edition" ><div class="text-wrapper" >OFFLINE®</div>
<div class="text-wrapper-2" >PORTLAND, OR</div></div>
<div class="text-wrapper-3" >01</div>
<div class="text-wrapper-4" >FIELD NOTES / 2026</div></div>
<div class="divider" ></div>
<div class="date-venue-and" ><div class="div-2" ><div class="fact-label" ><div class="vector-wrapper" ><img class="vector" src="img/image.svg" /></div>
<div class="text-wrapper-5" >WHEN</div></div>
<div class="text-wrapper-6" >Sat, October 17, 2026</div>
<p class="text-wrapper-7" >10:00 AM – 5:00 PM PT</p></div>
<div class="div-2" ><div class="fact-label" ><div class="vector-wrapper" ><img class="img" src="img/vector.svg" /></div>
<div class="text-wrapper-5" >WHERE</div></div>
<div class="text-wrapper-6" >The Redd on Salmon</div>
<div class="text-wrapper-7" >Portland, Oregon</div></div>
<div class="div-2" ><div class="fact-label" ><div class="vector-wrapper" ><img class="vector-2" src="img/vector-4.svg" /></div>
<div class="text-wrapper-5" >WHAT</div></div>
<div class="text-wrapper-6" >Talks &amp; workshops</div>
<div class="text-wrapper-7" >In person</div></div></div></div>
<div class="registration-card" ><div class="div-3" ><div class="registration-label" ><div class="text-wrapper-8" >EVENT REGISTRATION</div>
<div class="text-wrapper-9" >01 / RSVP</div></div>
<div class="text-wrapper-10" >Save your spot</div>
<p class="p" >Fill in your details to reserve a free ticket.</p></div>
<div class="general-admission" ><div class="ticket-icon-tile" ><div class="ticket" ><img class="vector-3" src="img/vector-3.svg" /></div></div>
<div class="ticket-details" ><div class="text-wrapper-11" >General admission</div>
<p class="text-wrapper-12" >Full-day access · 1 attendee</p></div>
<div class="text-wrapper-13" >FREE</div></div>
<div class="div" ><div class="name-fields" ><div class="div-4" ><div class="field-label" ><div class="text-wrapper-14" >First name</div>
<div class="text-wrapper-15" >*</div></div>
<div class="input" ><div class="text-wrapper-16" >Jamie</div></div></div>
<div class="div-4" ><div class="field-label" ><div class="text-wrapper-14" >Last name</div>
<div class="text-wrapper-15" >*</div></div>
<div class="input" ><div class="text-wrapper-16" >Rivera</div></div></div></div>
<div class="div-3" ><div class="field-label" ><div class="text-wrapper-14" >Email address</div>
<div class="text-wrapper-15" >*</div></div>
<input class="input-2" placeholder="you@example.com" type="email" /></div>
<div class="div-3" ><div class="field-label" ><div class="text-wrapper-14" >Organization</div>
<div class="text-wrapper-17" >(optional)</div></div>
<input class="input-2" placeholder="Studio or company name" type="text" /></div></div>
<div class="optional-event" ><div class="unchecked-checkbox" ></div>
<p class="text-wrapper-18" >Email me news about future Offline events.</p></div>
<div class="registration-action" ><div class="reserve-my-spot" ><div class="text-wrapper-19" >Reserve my spot</div>
<div class="continue-arrow" ><img class="vector-4" src="img/vector-2.svg" /></div></div>
<p class="text-wrapper-20" >Your ticket will be sent to the email above.</p></div></div></div>
</body>
</html>
```
## globals.css:
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Mono-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Mono-Medium";
  src: local("IBM Plex Mono-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Space Grotesk-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Space Grotesk-Bold";
  src: local("Space Grotesk-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}

```
## style.css:
```
.event-and {
  display: flex;
  align-items: flex-start;
  gap: 64px;
  padding: 56px 112px 64px;
  position: relative;
}

.event-and .event-overview {
  display: flex;
  flex-direction: column;
  width: 640px;
  align-items: flex-start;
  gap: 26px;
  position: relative;
}

.event-and .div {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-and .event-category {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  position: relative;
  flex: 0 0 auto;
}

.event-and .event-bullet {
  position: relative;
  width: 8px;
  height: 8px;
  background-color: #19372b;
  border-radius: 4px;
}

.event-and .THE-CREATIVE {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #19372b;
  font-size: 12px;
  letter-spacing: 1.05px;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .go-offline-get {
  position: relative;
  align-self: stretch;
  font-family: "Space Grotesk-Bold", Helvetica;
  font-weight: 700;
  color: #192820;
  font-size: 88px;
  letter-spacing: -5.3px;
  line-height: 82px;
}

.event-and .a-one-day-gathering {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 17px;
  letter-spacing: 0;
  line-height: 26px;
}

.event-and .offline-event {
  position: relative;
  width: 640px;
  height: 274px;
  background-color: #19372b;
  border-radius: 13px;
  overflow: hidden;
}

.event-and .parametric-rosette {
  position: absolute;
  top: 0;
  left: 0;
  width: 640px;
  height: 274px;
}

.event-and .poster-edition {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
  position: absolute;
  top: 24px;
  left: 27px;
}

.event-and .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #dbfa75;
  font-size: 12px;
  letter-spacing: 1px;
  line-height: 17px;
  white-space: nowrap;
}

.event-and .text-wrapper-2 {
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #d1dfca;
  font-size: 11px;
  letter-spacing: 0.7px;
  line-height: 16px;
  position: relative;
  width: fit-content;
  white-space: nowrap;
}

.event-and .text-wrapper-3 {
  position: absolute;
  top: 76px;
  left: 22px;
  font-family: "Space Grotesk-Bold", Helvetica;
  font-weight: 700;
  color: #dbfa75;
  font-size: 91px;
  letter-spacing: -4px;
  line-height: 96px;
  white-space: nowrap;
}

.event-and .text-wrapper-4 {
  position: absolute;
  top: 233px;
  left: 27px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #d1dfca;
  font-size: 10px;
  letter-spacing: 1px;
  line-height: 15px;
  white-space: nowrap;
}

.event-and .divider {
  position: relative;
  align-self: stretch;
  width: 100%;
  height: 1px;
  background-color: #d4d8ca;
}

.event-and .date-venue-and {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-and .div-2 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.event-and .fact-label {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.event-and .vector-wrapper {
  position: relative;
  width: 16px;
  height: 16px;
}

.event-and .vector {
  position: absolute;
  width: 90.94%;
  height: 90.94%;
  top: 9.06%;
  left: 9.06%;
}

.event-and .text-wrapper-5 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #19372b;
  font-size: 11px;
  letter-spacing: 0.9px;
  line-height: 16px;
  white-space: nowrap;
}

.event-and .text-wrapper-6 {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #192820;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.event-and .text-wrapper-7 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .img {
  position: absolute;
  width: 86.77%;
  height: 95.10%;
  top: 4.90%;
  left: 13.23%;
}

.event-and .vector-2 {
  position: absolute;
  width: 86.77%;
  height: 78.44%;
  top: 21.56%;
  left: 13.23%;
}

.event-and .registration-card {
  flex-direction: column;
  gap: 22px;
  padding: 30px 32px;
  flex: 1;
  flex-grow: 1;
  background-color: #fffef8;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid;
  border-color: #d4d8ca;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-and .div-3 {
  flex-direction: column;
  gap: 6px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-and .registration-label {
  justify-content: space-between;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-and .text-wrapper-8 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #19372b;
  font-size: 11px;
  letter-spacing: 1.2px;
  line-height: 17px;
  white-space: nowrap;
}

.event-and .text-wrapper-9 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #4e5d52;
  font-size: 11px;
  letter-spacing: 0.65px;
  line-height: 17px;
  white-space: nowrap;
}

.event-and .text-wrapper-10 {
  position: relative;
  align-self: stretch;
  font-family: "Space Grotesk-Bold", Helvetica;
  font-weight: 700;
  color: #192820;
  font-size: 41px;
  letter-spacing: -1.9px;
  line-height: 46px;
}

.event-and .p {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
}

.event-and .general-admission {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 13px 14px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #edf1e2;
  border-radius: 9px;
  overflow: hidden;
}

.event-and .ticket-icon-tile {
  display: inline-flex;
  align-items: flex-start;
  padding: 8px;
  position: relative;
  flex: 0 0 auto;
  background-color: #fffef8;
  border-radius: 7px;
  overflow: hidden;
}

.event-and .ticket {
  position: relative;
  width: 20px;
  height: 20px;
}

.event-and .vector-3 {
  position: absolute;
  width: 90.94%;
  height: 78.44%;
  top: 21.56%;
  left: 9.06%;
}

.event-and .ticket-details {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 3px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.event-and .text-wrapper-11 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #192820;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .text-wrapper-12 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 17px;
  white-space: nowrap;
}

.event-and .text-wrapper-13 {
  position: relative;
  width: fit-content;
  font-family: "IBM Plex Mono-Medium", Helvetica;
  font-weight: 500;
  color: #19372b;
  font-size: 12px;
  letter-spacing: 0.7px;
  line-height: 16px;
  white-space: nowrap;
}

.event-and .name-fields {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-and .div-4 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
  position: relative;
  flex: 1;
  flex-grow: 1;
}

.event-and .field-label {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  position: relative;
  flex: 0 0 auto;
}

.event-and .text-wrapper-14 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #192820;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .text-wrapper-15 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .input {
  display: flex;
  align-items: flex-start;
  padding: 11px 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #fffef8;
  border-radius: 7px;
  overflow: hidden;
  border: 1px solid;
  border-color: #bfc8bb;
}

.event-and .text-wrapper-16 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #5c6a60;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.event-and .input-2 {
  padding: 11px 12px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #fffef8;
  border-radius: 7px;
  overflow: hidden;
  border: 1px solid;
  border-color: #bfc8bb;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #5c6a60;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 20px;
  white-space: nowrap;
}

.event-and .text-wrapper-17 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

.event-and .optional-event {
  display: flex;
  align-items: center;
  gap: 10px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.event-and .unchecked-checkbox {
  position: relative;
  width: 17px;
  height: 17px;
  background-color: #fffef8;
  border-radius: 4px;
  border: 1px solid;
  border-color: #8c9a8d;
}

.event-and .text-wrapper-18 {
  position: relative;
  flex: 1;
  margin-top: -1px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 13px;
  letter-spacing: 0;
  line-height: 19px;
}

.event-and .registration-action {
  flex-direction: column;
  gap: 10px;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  display: flex;
  align-items: flex-start;
  position: relative;
}

.event-and .reserve-my-spot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #dbfa75;
  border-radius: 8px;
  overflow: hidden;
}

.event-and .text-wrapper-19 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #192820;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.event-and .continue-arrow {
  position: relative;
  width: 21px;
  height: 21px;
}

.event-and .vector-4 {
  position: absolute;
  width: 82.60%;
  height: 78.44%;
  top: 21.56%;
  left: 17.40%;
}

.event-and .text-wrapper-20 {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #4e5d52;
  font-size: 12px;
  letter-spacing: 0;
  line-height: 18px;
  white-space: nowrap;
}

```
# OUTPUT:
<img width="1082" height="710" alt="image" src="https://github.com/user-attachments/assets/a498d6f8-0e18-40a5-842a-9e40fe712fa6" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.

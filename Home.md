# Welcome to the NestEggDemo wiki!

## Problem Statement / 
“As a tenant I want to see the current status of my lease at a glance, and have instant access to important actions like paying rent and reporting maintenance issues.”
[Full Project Guidelines](https://docs.google.com/document/d/1yglfaKPdiqf2WkTCSGhc9v3YeS2WUnlDj_EVHXUZTNk/edit)

I spent most of my time thinking through the interaction on the home page.
Some of the things I was thinking through were: 
* What are the fundamental elements users need to see on this page? / What are the *most common use cases*?
* How do I want users to *navigate* through my application? 
* And, on a more subjective level, how do I want this App to look and feel?

I iterated through several different designs for the home page
# Design 1
![homepage 1](https://s3.us-east-2.amazonaws.com/nestegg-demo/HomeMenu1.png)
* green drop down notifications (I imagine that the user would be able to set notifications for themselves for rent payments, etc.) with an easy to access CTA (i.e. 'Pay Rent')
* A clear welcome screen. Apartment info accessible through icon.
* Clearly laid out functions for common use cases

# Design 2
![homepage 2](https://s3.us-east-2.amazonaws.com/nestegg-demo/HomeMenu2.png)
* I decided to remove the bottom navigation, because I figured that all of the main use cases were covered by the list items in the main menu, so why not simplify the screen?
* I also added a hamburger drawer menu, which could contain navigation to other pages (settings, etc.)
![drawer menu](https://s3.us-east-2.amazonaws.com/nestegg-demo/DrawerMenu.png)
* I added a "message" icon beneath the "info" icon -- quick way to contact landlord, register complaints, etc.
* Added NestEgg icon. 

# Design 3
![homepage 3](https://s3.us-east-2.amazonaws.com/nestegg-demo/HomeMenu3.png)
* I decided to switch from a LIST layout of the menu to the CARD layout for a couple of reasons. One was simply aesthetic - I wanted to try using a more visual look-and-feel, esp. as that is becoming more of a trend in app development. Users want to immediately be able to identify the path for their use case at-a-glance, without reading text. The second was that I figured that their might be many more use cases than the ones listed in Design 2. But I didn't want to keep increasing the length of my list: I want all the basic functionality to my accessible immediately from the home screen, without the user having to scroll. So I figured a card approach to categorizing app features would be a good way to handle scaling up in terms of features available on the app.
* Moved notifications from a notification popup to a badge that'll appear on the category it pertains to. 

# Design 3a
![homepage 3a](https://s3.us-east-2.amazonaws.com/nestegg-demo/AddHome.png)
* First-time users are going to have to have some way to locate the apartment/house that they live at.

# Example Mockups of Internal Pages
![ReportProblem](https://s3.us-east-2.amazonaws.com/nestegg-demo/ReportProblem.png)
![Maintenance](https://s3.us-east-2.amazonaws.com/nestegg-demo/Maintenance.png)


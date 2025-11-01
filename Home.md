# 1. All the features from Sprint 2:
All the necessary features were adequately implemented prior to the development of Sprint 3. 

### From the Sprint 2:
* Fingerprint
* Screen Brightness
* Authentication - Login View
* External Services - Supabase
* Login and Regiter Screen
* News Feed Screen
* News Detail

### From this Sprint 3:
* Caching Strategies
* Managing Local Storage
* Multithreading
* Eventual Connectivity Strategy


# 2. Eventual connectivity scenarios:
## 1
### Scenario: 
A user is navigating through the app and loses connection.

### Solution: 
The app periodically fetches from the database a extended amount of what the user is seeing. Not only what appears in screen, that way if the user loses connection the user has available additional information until the connection returns.
## 2
### Scenario: 
A user is filing a review and the app loses connection.

### Solution 2: 
The app saves a draft locally when the user clicks publish. And publishes the draft saved locally when the connection is restored.


# 3. Business Questions to implement
## BQ1
Should we implement a feature that shows users their personal bias score based on their rating patterns compared to community averages?
## BQ2
Is there a statistically significant difference in the veracity ratings of articles based on their original source?
## BQ3 
What is the conversion rate of users who enter the app via a shared article into active users who contribute ratings?
## BQ4 
What is the distribution of user-assigned ratings for veracity and political bias across different news categories?

Implemented by Jose Botello

## BQ5
How does user engagement (session length and completion rates) correlate with the accuracy of their veracity ratings, and can we use this to improve both user experience and data quality?

# 4. Multithreading/Concurrency Strategy:
# 5. Local Storage Strategy:
# 6. Eventual Connectivity Strategy:
# 7. Caching Strategy:

## Ethics Video:

https://uniandes-my.sharepoint.com/:v:/r/personal/j_botello_uniandes_edu_co/Documents/[EthicsS3.mp4](https://uniandes-my.sharepoint.com/:v:/r/personal/j_botello_uniandes_edu_co/Documents/EthicsS3.mp4?csf=1&web=1&e=8kLXht&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)?csf=1&web=1&e=8kLXht&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D

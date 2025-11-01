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
* Comment Realization by users


# 2. Eventual connectivity scenarios:
1. A user is navigating through the app and loses connection.
The app periodically fetches from the database a extended amount of what the user is seeing. Not only what appears in screen, that way if the user loses connection the user has available additional information until the connection returns.
2. A user is filing a review and the app loses connection.
The app saves a draft locally when the user clicks publish. And publishes the draft saved locally when the connection is restored.


# 3. Business Questions to implement
* BQ1 Should we implement a feature that shows users their personal bias score based on their rating patterns compared to community averages?
* BQ2 Is there a statistically significant difference in the veracity ratings of articles based on their original source?
Implemented by Samuel Ramírez in Kotlin
* BQ3 What is the conversion rate of users who enter the app via a shared article into active users who contribute ratings?
* BQ4 
What is the distribution of user-assigned ratings for veracity and political bias across different news categories?
Implemented by Jose Botello
* BQ5
How does user engagement (session length and completion rates) correlate with the accuracy of their veracity ratings, and can we use this to improve both user experience and data quality?

# 4. Multithreading/Concurrency Strategy:
As an app that has constant API petitions to its database. The app can not allow these petitions to crash the main thread. Or if a petition crashes, it can not crash the entire app. To solve this problem the team implemented a multi-thread strategy. Were every API task has its own independent thread. When an API is called. A thread is initialized to complete this task
# 5. Local Storage Strategy: 
In our application, we use Room Database as the local storage solution. Room stores data in an SQLite database on the device, which means the information remains available even when there is no internet connection. We define our data models and database operations using @Entity and @Dao, allowing us to manage CRUD operations in a clean and efficient way. Room also handles threading with coroutines and Flow, and supports schema version control to keep the database stable over time. Thanks to this, the app can display previously loaded information without needing to request data from the server every time.
# 6. Eventual Connectivity Strategy:
* Stragegy 1: Here the team used the advantage of having available a local storage within the device. In optimal conditions the user writes a comment pushes the button and when reloading the page it appears. When not having internet connection, we as a team do not want the app to crash or the user to lose its ideas. For that the app must save locally the comment. And when connection is restored the comment is published and seen in the app.
* Strategy 2: This strategy makes the app handle moments when there is no internet in a simple and friendly way. The app keeps checking if there is a connection or not. When the internet goes away, it shows a clear message at the top saying something like “No internet, trying to reconnect,” so the user knows what is happening. The app does not crash or stop working — it waits quietly. When the internet comes back, the message disappears and everything continues normally. This helps keep the user calm and informed instead of confused.
# 7. Caching Strategy: 
We implemented a Cache-First caching strategy. This means that when the app needs data, it first tries to load it from the local Room database. This makes the app faster and allows it to work smoothly even when the internet connection is slow or temporarily unavailable. When the device is online, the data is refreshed from the server and the local cache is updated, ensuring the information stays accurate. We also apply an automatic cache expiration system, so outdated data gets replaced with new data after a certain amount of time. This keeps the application efficient, up-to-date, and responsive.

## Ethics Video:

https://uniandes-my.sharepoint.com/:v:/g/personal/j_botello_uniandes_edu_co/EXOuTvdIlsNBpaH2vquhu6sBAHY8OWC7IYwQ9dgwThMBww?e=bSCHZP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D

## Kotlin Repo
https://github.com/Moviles-202520/Sprint-3-Kotlin.git

## Flutter Repo

https://github.com/Moviles-202520/Sprint-3-Flutter.git
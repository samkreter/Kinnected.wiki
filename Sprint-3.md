Below are our three views, Login, Create 1Account and Profile View. We have decided to combine the login and Create Account views into one page but still have independent controllers in the app. 

Go to the link at the beginning of the document to go to the production app. Now you can create users, login and logout. We also have all user data, company and job data generated for seeding the database. 


Data Visualization Plans
For the data visualization we have created a visual network graph for displaying everything that is connected to you. This will make it very easy to see your professional connected network. See image on document



Testing Edge Cases
Case 1: If too many users register (i.e. 1,000,000) - app will likely crash, but could take a while to sign in.  Case 2: User can try to overload email or password when logging in - cuts off after 64 characters and will not let users bypass login credentials. Case 3: User can add too many friends/connections - related to too many registered users. App will likely crash or be painfully slow especially when trying to view friend list/connections. Case 4: User can try to register giving minimal info. All fields are required to log in, although it may allow a user to register with just email and password. Case 5: User creates bot to add false connections to overpopulate database. Users have a limit of 200 connections for first version. Case 6: If too many users try to sign in or process requests simultaneously the app will most likely crash or cancel requests and will require users to send request again. Case 7: If users try to access unauthorized pages the back end will reroute users to sign in page to input credentials. 

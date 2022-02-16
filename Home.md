# High Level Context Analysis Diagram
<img src="https://user-images.githubusercontent.com/70861070/153706664-ffa689f6-3950-42a2-b558-0f3a71712761.png" alt="drawing" width="700"/>

# User Personas
## Property Owners
Property owners will be able to list properties and add tags to reach a wider audience. If property owners notice negative reviews about some property they sold or about themselves, then they can respond to those public reviews for clarification and perhaps improve their services. Knowing how expensive NYC is as well, we will also provide property owners with information about competitive listings in the area so that they can make more informed decisions on how to list their properties. Lastly, since one of our main goals is to make communication between buyers and sellers much easier, we allow property owners to also directly message any other user on the platform.

## Buyers
Buyers are the primary focus of our project. Primarily, buyers will be able to search for property listings with optional filters. When a buyer finds a desired list of properties, the buyer can then view information about the property and its surrounding area; additionally, we provide buyers data on the reputation of those properties, the sellers, and the neighborhoods. Once a choice has been made, the buyer can proceed to contact the seller through our built-in messaging system and/or schedule a tour of the property. If buyers feel they got a bad deal, they can leave reviews for the property and/or seller along with messaging other buyers directly and warning them about their negative experiences.

## Administrators
Administrators will verify and authenticate user accounts, ensuring that they are the true owners of their respective accounts. 

Administrators will also moderate and maintain user reviews and comments to make sure they don't violate community guidelines and HouseMe's terms and conditions. Administrators will have the ability to mute associated accounts and remove reviews. The system will also have an automated system to detect certain keywords and flag inappropriate posts, alleviating the administrator from having to review all content manually. Administrators can also remove unverified property listings and ban the sellers/house-owners with bad reputation or a history of making fake listings.

## Database
The database is the backbone of our application. It will handle the HouseMe bootstrapping, managing user and business accounts, allowing all users to search and access information, and provide the administrators with the ability to moderate the platform and track verified and unverified users and listings.

# Epics
## Create and Manage Property Listings (Property Owners)
Property owners can provide details about the properties, e.g., image(s), description, features, and available hours for tours. Property owners will have to register as a seller when signing up to be able to use this feature.
* As a property owner, I want to be able to give the most details I can to reach a wider audience.
* As a property owner, I want potential buyers to know what days and times I am available.
* As a property owner, I want to be able to easily manage the property listing pages I put up.

## Respond to User Reviews (Property Owners)
Users can leave reviews for property owners and/or their property listings. Allowing sellers to respond to complaints is just as important to clear any doubts or misunderstandings. Property owners can directly reply to review comments written by buyers on their property listing and business pages.
* As a property owner, I want to be able to maintain an excellent relationship with the public.
* As a property owner, I want to be able to see what I did wrong in the last interaction so that I can improve.
* As a property owner, I want to know whether most people I've done business with were satisfied, or if I need to adjust my operations.

## Account Registration and Management (Property Owners and Buyers)
Buyers and property owners can register their accounts and browse for properties or list their properties. They can log in to our website with the accounts they created. They can also edit their profile and add extra security.
* As a buyer, I want to be able to register my account by providing an email address, username and password.
* As a buyer, I want to be able to edit and update my account profile.
* As a buyer, I want to be able to log into my account using my username and password.
* As a buyer, I want to be able to reset my password if I forget the password or want to change it.

By posting the picture and description of a property, property owners will be able to list their properties on our website and advertise them to the users.
* As a property owner, I want to be able to register my account by providing an email address, username and password.
* As a property owner, I want to be able to update my account information.
* As a property owner, I want to be able to login to my account using my credentials.
* As a property owner, I want to be able to track and manage all my property listings in a single tab.
* As a property owner, I want to be able to reset my password if I forget the password or want to change it.

## Message Other Users (Property Owners and Buyers)
All users should be able to search other users and message them. This is done to encourage transparency, which is one of main focal points of our application.
* As a buyer, I want to be able to message property owners for scheduling a meeting or ask some questions on a particular listing they made.
* As a buyer, I want to be able to message other buyers.
* As a property owner, I want to be able to chat with potential buyers/renters and schedule a meeting with them.
* As a property owner, I want to be able to message other property owners.

## Search Properties and Property Owners (Property Owners and Buyers)
A buyer will be able to search for property listings. They will be able to look for properties in a certain borough they are looking to live in and once the user selects a borough, the wireframe will show all the listings in that borough and the analytical data related to that borough will be displayed.
* As a buyer, I want to be able to select a borough I want to live in and look for listings in that particular borough.
* As a buyer, I want to be able to select a property listing I'm interested in, see more information about it, and schedule a tour with the property owner.
* As a buyer, I want to be able to search for a property I toured and leave a review or comment on it.

A property owner can also search for listings other property owners have made and compare their listings with them. This would allow property owners to make sure that they are not overvaluing their property and compare their listing with their competitors.
* As a property owner, I want to be able to search for other listings and see how my listing compares to my competitors.
* As a property owner, I want to be able to search for my listing and view the buyer reviews and comments.  

## Leave Ratings for Properties, Sellers, and Neighborhoods (Buyers)
Buyers should be able to help other buyers make informed decisions and public ratings is a good way to keep sellers transparent and help the public find great sellers and be alert of shady business practices. Buyers can leave a 1-5 star rating for any of the three entities mentioned as well as provide discrete data. For property owner reviews, some of these data include: fairness, transparency, and reachability. For property listings, some data include: spacious, great view, and parking availability.
* As a buyer, I want to be able to review a property listing to let others know what I saw during a tour of the place.
* As a buyer, I want to be able to review a neighborhood to let others know what to expect when considering a property near the area.
* As a buyer, I want to be able to leave a review for property owners so others can know what to expect when doing business with the seller.
* As a buyer, I want to be able to see what others have said about certain property owners, properties, and neighborhoods.

## Scheduler a Tour (Buyers)
After sellers list their availability for tours, buyers can see those days and hours and proceed to request a tour on one of the available dates and times. Timeslots that are not available will be marked as unavailable so scheduling conflict will not happen.
* As a buyer, I want to be able to easily schedule an appointment to see the property.
* As a buyer, I want to see what days and times the property owner is available for tours.
* As a buyer, I want to be able to see which timeslots are already booked so I can avoid those and save time.

## Manage User Accounts (Administrators)
Anyone can register accounts, but some accounts may be malicious. It is up to the administrators to make sure accounts on the platform are legitimate.
* As an administrator, I want to be able to see technical information about users to catch suspicious accounts.
* As an administrator, I want to be able to warn and ban users who act inappropriately on the platform or are not real users.
* As an administrator, I want to be able to help users with account issues.

## User Authentication (Administrators)
Anyone can register as a property owner, but to verify whether one is legitimate is tougher. Administrators can help ease this by authenticating each property owner account.
* As an administrator, I want to be able to keep the platform as secure as possible by verifying legitimate property owners.
* As an administrator, I want to be able to help ease buyer concern of scams by marking certain property owner accounts as being potentially fraudulent.

## Moderate Posts, Comments, and Reviews (Administrators)
Site administrators need to be available on the platform to monitor for bad behavior, suspicious users, and potential scams.
* As an administrator, I want to have the ability to delete reviews that go against our guidelines or are fake.
* As an administrator, I want to be able to manage a list of banned words that are inappropriate for use on the platform.

# Activity Diagrams
## Register New Account (Property Owners and Buyers)
<img src="https://user-images.githubusercontent.com/70861070/154195724-5eabf50e-b69f-483c-a6d1-5923230c8c34.png" alt="drawing" width="1000"/>

## Login Page (Property Owners and Buyers)
<img src="https://user-images.githubusercontent.com/70861070/154193463-2ce25690-e375-4a97-8f16-bb702dba19bd.png" alt="drawing" width="1000"/>
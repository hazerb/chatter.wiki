
## **1. Functional Requirements**

- ### **1.1 User Requirements**

- #### **1.1.1 Registration**
    - **1.1.1.1** Users shall be able to register by providing name, surname, unique email address and password.
    - **1.1.1.2** Users shall validate the email address for completing the registration phase.

- **1.1.2** Users shall login by email and password provided.
- **1.1.5** Users shall be able to twit about anything and create topic.
- **1.1.3** Users shall be able to search users and topics
- **1.1.4** Users shall be able to view profile pages of people and twits of them
- **1.1.5** Users shall be able to like or dislike twits
- **1.1.6** Users shall be able to follow or unfollow other users
- **1.1.6** Users shall be able to delete twits
- **1.1.7** Users shall be able to log out from his account.
- **1.1.8** Users shall be able to delete his account.

- #### **1.1.11 Profile Page**

    - **1.1.11.1** Users shall be able to see likes that are made by other users. 
    - **1.1.11.2** Users shall be able to see their twits.
    - **1.1.11.3** Users shall be able to see notifications


- #### **1.1.12 Twit Page**

    - **1.1.12.1** Users shall be able to twit.
    - **1.1.12.2** User shall be able to delete twit.
    - **1.1.12.3** Users shall be able to see popular topics.

- #### **1.1.13 Search Page**

    - **1.1.13.1** Users shall be able to search other users and topics.

- ### **1.2 System Requirements**

  - #### **1.2.1 Search**

    - **1.2.1.1** System shall support basic search of the available content.

  - #### **1.2.2 Homepage**                                                                          

    - **1.2.2.1** System shall provide a homepage for each user, showcasing twits of followed people and popular topics.

  - #### **1.2.3 Profile Page**                                                                          

    - **1.2.3.1** System shall provide a profile page for each user, showcasing their twits

  - #### **1.2.4 Notifications** 

    - **1.2.4.1** System shall provide a notification mechanism for informing users when somebody likes his/her twit
    
  - **1.2.6** System shall provide a text editor for twitting.

## **2. Nonfunctional Requirements**

- ### **2.1 Activity Streams**

  - **2.1.1** System shall obey [W3C Standards](https://www.w3.org/standards/)
  - **2.1.2** System shall follow [W3C Activity Streams Model](https://www.w3.org/TR/activitystreams-core/)

- ### **2.2 Availability & Accessibility**
  - **2.2.1** The system shall be available as a web application
  - **2.2.2** Applications shall be available in English and Turkish.
  - **2.2.3** The system shall notify users in case of a failure.

- ### **2.4 Security**
  - **2.4.1** The system shall be protected from unauthorized accesses and attacks to the system and its stored data according to [KVKK](https://www.mevzuat.gov.tr/MevzuatMetin/1.5.6698.pdf)  
  - **2.4.2** The system shall force users to use strong passwords.
  - **2.4.3** The system shall store only the hashed version of passwords.
  - **2.4.4** The system shall provide a validation code for users during registration.
  - **2.4.5** The system shall be protected against SQL injection and DDOS attacks.  
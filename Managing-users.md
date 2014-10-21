## ROADMAP

### Overview

In order to use the OpenHIM you have to be a registered user with the relevant permissions:
A default super/admin user is provided when you first run the OpenHIM

## User types:
**Default admin user **

`username: root@openhim.org
password: openhim-password`

NB: It is recommended that you change these as soon as you have installed the him to avoid abuse.

**Other users:**
Using the default admin user, you may create other users. these too may belong to the admin group or may belong to other groups. 

NB: Users that belong to the admin group are Super Users.

**Purpose:**

Users accounts are created in order to give users of the system an certain capabilities depending on the groups to which they belong. Users can access these capabilities through the OpenHIM console

### Differentiate from API clients:

Clients are a special kind of user that can route transactions through the OpenHIM via the API
further details  are provided in [this section](https://github.com/jembi/openhim-console/wiki/Getting-started-guide#clients) 

### User Groups:

There are 2 kinds of group

1. The 'admin' group this one is the super user group that grants users all permissions
2. Then the rest are defined by the system administrator and in the channels, an admin can 
set whether the group has any the Roles below.

### Roles

The roles are pretty self explanatory and are listed below with some brief explanations.

1. Can view channel transactions
2. Can view channel transaction bodies - bodies may contain private patient data
3. Can re-run transactions. - this needs to be done with good reason because it may cause downstream duplicates and data corruption.


### Walk through and examples

1. To add a user as an admin user, navigate to the admin section and click the button to add the user.

Required fields, are as follows:

1. Email - This needs to be a valid and unique email address
2. First Name 
3. Last Name
4. Groups
5. Password and Confirm Password

Optional Fields are as follows:

1. MSISDN - should u want to receive sms alerts
2. Recieve daily reports, via email
3. Receive weekly reports, via email
4. Filter & List settings: here you may pre-define how you want to view your transactions




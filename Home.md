Welcome to the ProtoShell wiki!

# Objective:
This is shell for the prototype of the TrustNet platform. MVP will have mobile as the only channel and frontend for end users. Hence idea is to build a working prototype that has real 
- Mobile App 
- API
- AIBackend


# Prototype use case:
UC1 - As an end user of TrustNet mobile app, 
given I have installed the app, 
when I open the app, 
then i should see an editable search text bar 

UC2 - As an end user of TrustNet mobile app, 
when i open the app and type a search text, 
then upon clicking the search button I should be shown 3 recommendation

# Solution

Mobile App during install:
- will ask permission to access phone book

Mobile App when opened:
- will read phone book contacts
- load main page

# User Journeys
```mermaid
journey
    title TrustNet App Install
    section Read Privacy and Permissions
      Read privacy promise: 3: Aara, Nidhi
      Read certifications: 4: Aara, Nidhi
      
    section Install App
      Provide phonebook access: 3: Aara
      Install app: 4: Aara, Nidhi
```

App design:


### [HOME](https://github.com/CMPUT301W23T10/QRgo/wiki)
## CRC Cards

### Player
Responsibilities | Collaborators
--|--
Use Device to add physical QR(Physical) | Device
Move from location to location | Account
Navigate System | QR(Physical)
Comment and interact with Players and QR(Virtual) | Geolocation
Can interact with other Player | Photo
Can add comments | System
n/a | OtherUser
n/a | QR(Virtual)

### System
Responsibilities | Collaborators
--|--
Provide ability for Player to navigate QRGO | Account
Convert QR(Physical) into QR(Virtual) | QR(Physical)
Allow Player to take Photo | Camera
Provide Player Geolocation | Geolocation
n/a | QR(Virtual)
n/a | Photo

### Account
Responsibilities | Collaborators
--|--
Retrieves and displays all Player related information from Database | Database
Provides option to sort and summarize Player related information | Player
Store photos associated with account | QR(Physical)
Can be searched for by other Player | QR(Virtual)
Display scoring summary | System
Show Player comments | n/a

### Database
Responsibilities | Collaborators
--|--
Store Account and Player associated data | Account
Store QR(Virtual) | QR(Virtual)
Track ownership of QR(Virtual) | System
n/a | Player

### Photo
Responsibilities | Collaborators
--|--
Taken by Player with Device | Device
Capture info about QR(Physical) | System
n/a | QR(Physical) 
n/a | Player

### Device
Responsibilities | Collaborators
--|--
Take photos of location | Photo
Scan QRCodes | System
n/a | QRCode
n/a | Player

### Geolocation
Responsibilities | Collaborators
--|--
Contain a QR(Physical) | Device
Visited by Player and Device | System
Logged into System | QR(Physical)
n/a | Player

### QR(Physical)
Responsibilities | Collaborators
--|--
Scanned by Player using Device | Device
Provides information for QRVirtual | Geolocation
n/a | QR(Virtual)
n/a | Player

### QR(Virtual)
Responsibilities | Collaborators
--|--
Stored within Database | Database
Associated with Account and has comments | Account
Have associated metadata of QR(Physical) | QR(Physical)
Virtual representation of QR(Physical) | Player

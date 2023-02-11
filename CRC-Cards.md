## CRC Cards

### Player
Responsibilities | Collaborators
--|--
Use Device to add physical QR(Physical) | Device
Move from location to location | Account
Navigate System | QR(Physical)
Comment and interact with OtherUser and QR(Virtual) | Geolocation
Can interact with other Player | Photo
n/a | System
n/a | OtherUser
n/a | QR(Virtual)

### Photo
Responsibilities | Collaborators
--|--
Taken by Player with Camera | Camera
Capture info about QRCode return value | System
n/a | QRCode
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
Contain a QRCode | Camera
Visited by Player and Camera | System
logged into System | QRCode
n/a | Player

### QRCode
Responsibilities | Collaborators
--|--
To be scanned by player using the camera | Camera
Contain information about QRscore | Geolocation
n/a | QRScore
n/a | Player

### QRScore
Responsibilities | Collaborators
--|--
Contain information about Player’s score | Account
Contained within the Accout | Player
n/a | QRCode

### System
Responsibilities | Collaborators
--|--
Convert QRCode into QRScore from Camera via a Photo and store it in Account| Account
n/a | Photo
n/a | Camera
n/a | QRCode
n/a | QRScore

### Account
Responsibilities | Collaborators
--|--
Retrieves and displays all Player related information from Database | Database
Provides option to sort and summarize Player related information | Player
Store photos associated with account | QR(Physical)
Can be searched for by other Player | QR(Virtual)
n/a | System


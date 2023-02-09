## CRC Cards

### Player
Responsibilities | Collaborators
--|--
Use Camera to scan QRCodes | Camera
Move from location to location | Account
n/a | QRCode
n/a | Geolocation
n/a | Photo

### Photo
Responsibilities | Collaborators
--|--
Taken by Player with Camera | Camera
Capture info about QRCode return value | System
n/a | QRCode
n/a | Player

### Camera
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
Store Player's QRScore | Account
Store info about each QRScore and location corresponding to each QRCode | Player
Store photos associated with account | Geolocation
n/a | QRScore

### OtherUser
Responsibilities | Collaborators
--|--
Have QRScore to be compared to Player | Player
-Store info about each QRScore and location corresponding to each QRCode | Geolocation
n/a | QRScore
n/a | Photo


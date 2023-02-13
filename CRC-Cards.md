### [HOME](https://github.com/CMPUT301W23T10/QRgo/wiki)
## CRC Cards

### Player
Responsibilities | Collaborators
--|--
Use Device to add QR(Physical) | Device
Maintain QR(virtual) collection | Account
Navigate System | QR(Physical)
Comment and interact with QR(Virtual) | Geolocation
Can interact with other Player via accounts | Photo
n/a | QR(virtual)


### Database
Responsibilities | Collaborators
--|--
Store Account and Player associated data | Account
Store QR(Virtual) | QR(Virtual)
add new QR(virtual) not already in the system via provided hash | n/a
add and remove owners of existing QR(virtual) | n/a
add and remove comments on existing QR(virtual) | n/a
validate uniqueness of account name | n/a

### Account
Responsibilities | Collaborators
--|--
Retrieves and displays all Player related information from Database | Database
Provides summary statistics for QR(virtual) collection | Player
Maintain ownership data of the player's QR(virtual) collection and written comments | QR(Physical)
Can be searched for by other Player | QR(Virtual)
Show Player comments | QR(Virtual)ListView
provide navigation tools to view a players collection and map | n/a

### ListOfAccounts
Responsibilities | Collaborators
--|--
Return a list of accounts from database as either a full list or based on search | Player
have sort options that convey ranking based on total score or total collected | Database
allow players to easily navigate to other accounts | Account

### QR(Virtual)
Responsibilities | Collaborators
--|--
Stored within Database | Database
has list of owners | Account
has list of comments | QR(Physical)
contain location and photo information from QR(physical) | Player
allow players to find nearby QR(physical) | n/a
calculate score, name, and visual representation from QR(physical) hash) | n/a
allow player to find nearby QR(virtual) | n/a
respect player's privacy settings regarding location when adding new code | n/a

### ListOfQR(virtual)
Responsibilities | Collaborators
--|--
Return a list of QR(virtual) from database as either full list, based on ownership ie, view only my codes, or location | Player
have sort options that convey ranking based on score | Database
allow players to easily navigate between detailed descriptions of each QR(virtual) in the list | Account

### MapView
Responsibilities | Collaborators
--|--
Show an interactive map with QR(physical) locations in relation to player or QR(virtual) | Player
allow players to view detailed information of a selected QR(virtual) | Database
n/a | QR(virtual)
n/a | GeoLocation

### QR(Physical)
Responsibilities | Collaborators
--|--
Scanned by Player using Device | Device
Provides information for QR(Virtual) | Geolocation
n/a | Player
n/a | Device

### Device
Responsibilities | Collaborators
--|--
Take photos of location | Photo
Scan QRCodes | QRCode(Physical)
provide location data of player | Player
hash an incoming scanned QR(Physical) | n/a
respect privacy setting when deciding on required fields of an incoming QR(Physical) | n/a

### Photo
Responsibilities | Collaborators
--|--
Taken by Player with Device | Device
Capture visual location info about QR(Physical) | QR(Physical) 
n/a | Player

### Geolocation
Responsibilities | Collaborators
--|--
Device position indicates location of a QR(Physical or player | Device
respects privacy settings | Player
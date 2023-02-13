CRC Cards will be posted here: 

[CRC Card Maker Web (for import) ](https://echeung.me/crcmaker/)

***
![Screen Shot 2023-02-13 at 1 07 22 PM](https://user-images.githubusercontent.com/69447243/218563879-183cc025-792f-46a6-8e97-d7a45ecf851d.png)

![Screen Shot 2023-02-13 at 1 09 25 PM](https://user-images.githubusercontent.com/69447243/218564183-2d245e42-6749-4804-84f4-28701e4fae3f.png)






***

EXPORTED CODE FOR THE ABOVE CLASSES GIVEN BELOW:
(just gotta import them in the CRC card maker web)


  [
  {
    "name": "I",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Download and sign up for the app",
      "Find QR codes",
      "Take pictures with the app",
      "Use the App",
      ""
    ],
    "collaborators": [
      "Player Profile",
      "Camera Activity",
      "Location Photo Activity",
      "Generally: all parts of the app",
      ""
    ]
  },
  {
    "name": "Player Profile",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Have and store name",
      "Store contact info",
      "Store QR codes that player has scanned",
      "Give data to other activities for display",
      ""
    ],
    "collaborators": [
      "Main Activity",
      "QR Fragment ",
      "Rank Fragment",
      "Edit Profile Activity",
      "Startup Fragment",
      ""
    ]
  },
  {
    "name": "QR Code",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Store general information about QR code (geolocation(s), pictures(s))",
      "Have unique name and monster-image",
      "Save comments and who else has scanned QR code",
      ""
    ],
    "collaborators": [
      "Main Activity",
      "Map Activity",
      "QR Camera & Location Photo Activity",
      "Player Profile",
      "Player Fragment",
      "Add message dialog",
      "Comment Fragment",
      "”Scanned by” Fragment",
      "QR Monster",
      "QR Fragment",
      ""
    ]
  },
  {
    "name": "Startup Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to sign up for app",
      "Obtain username and contact email",
      ""
    ],
    "collaborators": [
      "Main Activity",
      "Player Profile",
      ""
    ]
  },
  {
    "name": "Main Activity",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Display username",
      "Display settings button",
      "Display list of QR codes scanned",
      "Display stats about QR code",
      ""
    ],
    "collaborators": [
      "Startup Fragment",
      "Edit Profile Activity",
      "QR Fragment",
      "Player Profile",
      "Swipe Bar",
      "QR List ArrayAdapter",
      ""
    ]
  },
  {
    "name": "Map Activity",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow users to browse map and look for scanned QR code markers",
      "Allow users to click on scanned QR code marker to view more info about that QR code",
      ""
    ],
    "collaborators": [
      "QR Fragment",
      "Swipe Bar",
      ""
    ]
  },
  {
    "name": "Edit Profile Activity",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow users to edit username and contact email"
    ],
    "collaborators": [
      "Main Activity",
      "Player Profile",
      ""
    ]
  },
  {
    "name": "Camera Activity",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to take picture of QR code",
      "Give user option to take photo of location",
      "Give user option to save geolocation",
      "Allow user to cancel and then retake photo",
      ""
    ],
    "collaborators": [
      "Swipe Bar",
      "-Location Photo Activity",
      "Photo Taken Dialogs",
      "Player Profile",
      "QR Code",
      ""
    ]
  },
  {
    "name": "Location Photo Activity",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to take photo of location surrounding QR code",
      "Allow user to retake photo",
      ""
    ],
    "collaborators": [
      "Photo Taken Dialogs",
      "Camera Activity",
      "Player profile",
      "QR Code",
      ""
    ]
  },
  {
    "name": "Photo Taken Dialogs",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Prompt user with screen that allows them to retake (photo location activity), cancel (camera activity), or proceed to next step"
    ],
    "collaborators": [
      "Camera Activity",
      "Location Photo Activity",
      "QR Code",
      "QR Fragment",
      "Player profile",
      ""
    ]
  },
  {
    "name": "QR Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Display QR monster nameDisplay QR monster score",
      "Display pictures taken of the QR code",
      "- Display the locationsDisplay comments",
      "Display other users that have scanned the same QR Code",
      ""
    ],
    "collaborators": [
      "Player Fragment",
      "Comment Fragment",
      "”Scanned by” Fragment",
      "Swipe Bar",
      "Main Activity",
      "Map Activity",
      "QR Code",
      "Camera Activity",
      ""
    ]
  },
  {
    "name": "Add Message Dialog",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow players to comment on QR codes"
    ],
    "collaborators": [
      "Player Profile",
      "QR Code",
      "Comment Fragment",
      ""
    ]
  },
  {
    "name": "Player Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Display Username",
      "Display player stats",
      "Display list of QR monsters caught by player",
      "",
      ""
    ],
    "collaborators": [
      "Rank Fragment",
      "QR Fragment",
      ""
    ]
  },
  {
    "name": "Rank Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to search for other players",
      "Display player rankings",
      ""
    ],
    "collaborators": [
      "Swipe Bar",
      "Player Fragment",
      "Player Profile",
      ""
    ]
  },
  {
    "name": "Comment Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Display comments left on a QR code",
      "Allow user to add comments",
      ""
    ],
    "collaborators": [
      "QR Fragment",
      "QR code",
      "Add message dialog",
      "Player Profile",
      ""
    ]
  },
  {
    "name": "Swipe Bar",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to navigate between Main Activity, Rank Fragment, Camera Activity, Map Activity"
    ],
    "collaborators": [
      "Main Activity",
      "Rank Fragment",
      "Camera Activity",
      "Map Activity",
      ""
    ]
  },
  {
    "name": "“Scanned by” Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Display other players that have scanned a QR code",
      "Allow users to look at other player profiles",
      ""
    ],
    "collaborators": [
      "QR Fragment",
      "Player Fragment",
      "QR Code",
      "Player Profile",
      ""
    ]
  },
  {
    "name": "Database",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Stores Information about QR codes",
      "Stores Information and scores of users"
    ],
    "collaborators": [
      "Most of classes",
      ""
    ]
  },
  {
    "name": "Comment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Hold user comment for image"
    ],
    "collaborators": [
      "QR Code",
      "QR Fragment",
      "I"
    ]
  },
  {
    "name": "Image",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Hold photo of QR"
    ],
    "collaborators": [
      "Database",
      "QR Fragment",
      "QR Code",
      "I"
    ]
  }
]

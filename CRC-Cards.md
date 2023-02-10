CRC Cards will be posted here: 

[CRC Card Maker Web (for import) ](https://echeung.me/crcmaker/)

***

<img width="816" alt="Screenshot 2023-02-10 at 2 11 05 PM" src="https://user-images.githubusercontent.com/112932817/218198330-6c03e9e0-1e25-4289-a9f6-c6ff110cc369.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 13 38 PM" src="https://user-images.githubusercontent.com/112932817/218198595-9cde84fe-17e3-4a22-8a40-b9caaa052ee6.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 14 01 PM" src="https://user-images.githubusercontent.com/112932817/218198631-944e040e-1d64-44fd-937b-75c92a830f8d.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 14 26 PM" src="https://user-images.githubusercontent.com/112932817/218198691-b6ed6eff-4041-4268-b0a7-afdc6dbe1abf.png">

<img width="815" alt="Screenshot 2023-02-10 at 2 14 39 PM" src="https://user-images.githubusercontent.com/112932817/218198718-ea77ace6-a248-4dae-8ffe-64e7d5bc0534.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 14 55 PM" src="https://user-images.githubusercontent.com/112932817/218198764-86ed72e9-34ce-4bc1-8066-f4eef85a1454.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 15 14 PM" src="https://user-images.githubusercontent.com/112932817/218198808-7dfccaab-51be-4869-866e-b38e1aaa0804.png">

<img width="819" alt="Screenshot 2023-02-10 at 2 15 25 PM" src="https://user-images.githubusercontent.com/112932817/218198844-a6e0e2f9-834b-489f-914b-1238e06f30c8.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 15 39 PM" src="https://user-images.githubusercontent.com/112932817/218198871-8ba01654-6928-41a3-a975-ebe65914ed19.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 15 53 PM" src="https://user-images.githubusercontent.com/112932817/218198929-7625b8ae-7ecb-4649-959e-36017bc19cbb.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 16 06 PM" src="https://user-images.githubusercontent.com/112932817/218198961-59e85f71-da33-4738-9695-b8c8e57cc620.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 16 24 PM" src="https://user-images.githubusercontent.com/112932817/218199013-7638eddd-617c-4c45-9b1d-a628520d3480.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 16 33 PM" src="https://user-images.githubusercontent.com/112932817/218199041-76054543-7273-4ea6-bc3d-399ac4450c7b.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 16 48 PM" src="https://user-images.githubusercontent.com/112932817/218199077-890e5f6f-9a07-47c4-9a1d-37ff1597cb98.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 17 08 PM" src="https://user-images.githubusercontent.com/112932817/218199133-4aa26889-c6fd-4c17-85f4-d5ec3c501cd9.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 17 19 PM" src="https://user-images.githubusercontent.com/112932817/218199162-88aa5116-9fbc-4e8e-86d1-bbeecc29174b.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 17 40 PM" src="https://user-images.githubusercontent.com/112932817/218199214-f0c52db8-cad0-4bb2-aebf-ee5ffb59cee5.png">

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
  }
]
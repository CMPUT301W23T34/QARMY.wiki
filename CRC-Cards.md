CRC Cards will be posted here: 

[CRC Card Maker Web (for import) ](https://echeung.me/crcmaker/)

***
[CRC_cards.pdf](https://github.com/CMPUT301W23T34/QARMY/files/10726536/CRC_cards.pdf)


![Screen Shot 2023-02-13 at 1 07 22 PM](https://user-images.githubusercontent.com/69447243/218563879-183cc025-792f-46a6-8e97-d7a45ecf851d.png)

![Screen Shot 2023-02-13 at 1 09 25 PM](https://user-images.githubusercontent.com/69447243/218564183-2d245e42-6749-4804-84f4-28701e4fae3f.png)


<img width="817" alt="Screenshot 2023-02-10 at 2 14 01 PM" src="https://user-images.githubusercontent.com/112932817/218198631-944e040e-1d64-44fd-937b-75c92a830f8d.png">

![Screen Shot 2023-02-13 at 1 10 11 PM](https://user-images.githubusercontent.com/69447243/218564352-5143f1a8-6806-4606-bde1-c6c4d86d4cc5.png)

![Screen Shot 2023-02-13 at 1 11 35 PM](https://user-images.githubusercontent.com/69447243/218564635-eeb87953-890c-470e-bf5c-415ee4855258.png)



<img width="818" alt="Screenshot 2023-02-10 at 2 14 55 PM" src="https://user-images.githubusercontent.com/112932817/218198764-86ed72e9-34ce-4bc1-8066-f4eef85a1454.png">

<img width="817" alt="Screenshot 2023-02-10 at 2 15 14 PM" src="https://user-images.githubusercontent.com/112932817/218198808-7dfccaab-51be-4869-866e-b38e1aaa0804.png">

<img width="819" alt="Screenshot 2023-02-10 at 2 15 25 PM" src="https://user-images.githubusercontent.com/112932817/218198844-a6e0e2f9-834b-489f-914b-1238e06f30c8.png">

![Screen Shot 2023-02-13 at 1 12 35 PM](https://user-images.githubusercontent.com/69447243/218564814-ddf31cd2-a2b2-4f78-9b17-6adf317b4acd.png)

![Screen Shot 2023-02-13 at 1 13 27 PM](https://user-images.githubusercontent.com/69447243/218565004-d0af184d-c58e-4e90-9c6b-8aca7fbfbce8.png)

<img width="816" alt="Screenshot 2023-02-10 at 2 16 06 PM" src="https://user-images.githubusercontent.com/112932817/218198961-59e85f71-da33-4738-9695-b8c8e57cc620.png">

![Screen Shot 2023-02-13 at 1 14 52 PM](https://user-images.githubusercontent.com/69447243/218565256-ecb2bece-d936-4639-ac96-d82a5c68332a.png)


<img width="818" alt="Screenshot 2023-02-10 at 2 16 33 PM" src="https://user-images.githubusercontent.com/112932817/218199041-76054543-7273-4ea6-bc3d-399ac4450c7b.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 16 48 PM" src="https://user-images.githubusercontent.com/112932817/218199077-890e5f6f-9a07-47c4-9a1d-37ff1597cb98.png">

<img width="816" alt="Screenshot 2023-02-10 at 2 17 08 PM" src="https://user-images.githubusercontent.com/112932817/218199133-4aa26889-c6fd-4c17-85f4-d5ec3c501cd9.png">

<img width="818" alt="Screenshot 2023-02-10 at 2 17 19 PM" src="https://user-images.githubusercontent.com/112932817/218199162-88aa5116-9fbc-4e8e-86d1-bbeecc29174b.png">

![Screen Shot 2023-02-13 at 1 15 47 PM](https://user-images.githubusercontent.com/69447243/218565402-d55d9b6a-f463-4f63-832e-7959055647c9.png)

![Screen Shot 2023-02-13 at 1 23 45 PM](https://user-images.githubusercontent.com/69447243/218567113-f51e7ace-80b7-41e1-b842-4d56cb4316fc.png)

![Screen Shot 2023-02-13 at 1 24 05 PM](https://user-images.githubusercontent.com/69447243/218567129-77b4ef72-db2c-410f-9d85-c302765b66e5.png)

![Screen Shot 2023-02-13 at 1 24 26 PM](https://user-images.githubusercontent.com/69447243/218567149-155400d2-438f-43bc-806c-c8cf18dd0140.png)





***

EXPORTED CODE FOR THE ABOVE CLASSES GIVEN BELOW:
(just gotta import them in the CRC card maker web)

[
  {
    "name": "User",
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
      "Camera",
      "Activities, Fragments, Dialogs"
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
      "New QR Code Fragment",
      "Player Profile",
      "Player Fragment",
      "Add message dialog",
      "Comment Fragment",
      "”Scanned by” Fragment",
      "QR Visual (Soldier)",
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
      "Swipe Bar"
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
    "name": "Camera",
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
      "New QR Code Fragment",
      "QR Code Rescan Snackbar",
      "Player Profile",
      "QR Code",
      ""
    ]
  },
  {
    "name": "New QR Code Fragment",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Allow user to take photo of location surrounding QR code",
      "Allow user to retake photo",
      "Allow user to disable geolocation",
      "Finish creation of a new QR code",
      ""
    ],
    "collaborators": [
      "Camera",
      "Player profile",
      "QR Code",
      ""
    ]
  },
  {
    "name": "QR Rescan Snackbar",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Prompt user to rescan QR code if unsuccessful"
    ],
    "collaborators": [
      "User",
      "Camera",
      "Main Activity"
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
      "Camera ",
      ""
    ]
  },
  {
    "name": "Confirmation Dialog",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Prompt the user to confirm an action"
    ],
    "collaborators": [
      "Player Profile",
      "QR Code",
      "Comment Fragment"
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
      "",
      "Confirmation dialog",
      "Player Profile",
      "Comment",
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
      "Map activity",
      "QR code",
      "Main Activity",
      "Rank Fragment",
      "Player Profile",
      "Comment"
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
      "Comment Fragment",
      "User"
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
      "New QR Code Fragment"
    ]
  },
  {
    "name": "QR Visual (Soldier)",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Provide a unique representation of the QR code"
    ],
    "collaborators": [
      "QR Code",
      "QR Fragment"
    ]
  }
]

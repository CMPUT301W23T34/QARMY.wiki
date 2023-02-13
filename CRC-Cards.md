CRC Cards will be posted here: 

[CRC Card Maker Web (for import) ](https://echeung.me/crcmaker/)

***
[CRC_cards.pdf](https://github.com/CMPUT301W23T34/QARMY/files/10726536/CRC_cards.pdf)

<img width="833" alt="Screenshot 2023-02-13 at 2 47 45 PM" src="https://user-images.githubusercontent.com/112932817/218582053-9b6aa803-f527-439b-85ce-2f6aa0d00fa9.png">

<img width="832" alt="Screenshot 2023-02-13 at 2 48 00 PM" src="https://user-images.githubusercontent.com/112932817/218582097-45ac1e61-1a56-41ea-b18e-e5a72a4ac363.png">

<img width="831" alt="Screenshot 2023-02-13 at 2 48 18 PM" src="https://user-images.githubusercontent.com/112932817/218582148-0d320d5c-af51-4291-a8c0-2faf27de78c1.png">

<img width="836" alt="Screenshot 2023-02-13 at 2 48 39 PM" src="https://user-images.githubusercontent.com/112932817/218582204-a7943b21-3b02-4c78-961d-5eb93dc3a384.png">

<img width="832" alt="Screenshot 2023-02-13 at 2 49 02 PM" src="https://user-images.githubusercontent.com/112932817/218582278-0b4834ef-0ede-4918-a3e4-874e2e738eb7.png">

<img width="834" alt="Screenshot 2023-02-13 at 2 49 15 PM" src="https://user-images.githubusercontent.com/112932817/218582326-0e0fb4d0-afea-468a-a8aa-e8a77d6aa758.png">

<img width="834" alt="Screenshot 2023-02-13 at 2 49 36 PM" src="https://user-images.githubusercontent.com/112932817/218582386-59dcc9b3-65a9-4fdd-804e-98fc97f3dd39.png">

<img width="833" alt="Screenshot 2023-02-13 at 2 49 51 PM" src="https://user-images.githubusercontent.com/112932817/218582450-f4b7dc82-fe00-427c-9d95-c6a6530c5bd7.png">

<img width="834" alt="Screenshot 2023-02-13 at 2 50 22 PM" src="https://user-images.githubusercontent.com/112932817/218582535-4277a045-5eed-4a9d-9fa2-ebf74206d87d.png">

<img width="827" alt="Screenshot 2023-02-13 at 2 50 35 PM" src="https://user-images.githubusercontent.com/112932817/218582591-541a692d-5f56-4807-b6d7-6c3dea1d3d7f.png">

<img width="835" alt="Screenshot 2023-02-13 at 2 50 57 PM" src="https://user-images.githubusercontent.com/112932817/218582644-1c8336fd-7fc0-4a1e-9661-88f690a6ff2f.png">

<img width="834" alt="Screenshot 2023-02-13 at 2 51 13 PM" src="https://user-images.githubusercontent.com/112932817/218582687-13e64714-243f-4358-8ee1-c1aee0a8a096.png">

<img width="835" alt="Screenshot 2023-02-13 at 2 51 29 PM" src="https://user-images.githubusercontent.com/112932817/218582737-eeccd744-5087-40dc-a28f-04bc4a213020.png">

<img width="833" alt="Screenshot 2023-02-13 at 2 51 42 PM" src="https://user-images.githubusercontent.com/112932817/218582791-087c5cb2-5aef-4629-90fa-a9c2ff2c466b.png">

<img width="835" alt="Screenshot 2023-02-13 at 2 52 08 PM" src="https://user-images.githubusercontent.com/112932817/218582870-2995c781-cdeb-4d57-9c6b-c2ed0ac174fc.png">

<img width="832" alt="Screenshot 2023-02-13 at 2 52 20 PM" src="https://user-images.githubusercontent.com/112932817/218582914-420733d0-991a-484b-a204-ae8feefb4e49.png">

<img width="832" alt="Screenshot 2023-02-13 at 2 52 33 PM" src="https://user-images.githubusercontent.com/112932817/218582962-60b10077-3c93-4367-8083-64c46fd8be90.png">

<img width="831" alt="Screenshot 2023-02-13 at 2 52 45 PM" src="https://user-images.githubusercontent.com/112932817/218583002-b1af0c03-f805-4b0d-bf07-c4bac88a3a52.png">

<img width="835" alt="Screenshot 2023-02-13 at 2 52 59 PM" src="https://user-images.githubusercontent.com/112932817/218583039-6257b1a8-3093-4591-804c-93c16bbbc853.png">

<img width="831" alt="Screenshot 2023-02-13 at 2 53 12 PM" src="https://user-images.githubusercontent.com/112932817/218583072-bf770055-80a8-4e3c-8eb6-273c2d4f9e29.png">

<img width="830" alt="Screenshot 2023-02-13 at 2 53 26 PM" src="https://user-images.githubusercontent.com/112932817/218583114-cbe36eeb-2363-4046-9fd3-cbd1fc2a73f3.png">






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

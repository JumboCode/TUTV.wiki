## User
* ID: Integer
* First Name: String
* Last Name: String
* Email: String
* Permissions: String (Member, Admin, Superuser)
* Request History: Array of Equipment Requests (Filter through all past equipment requests for a given user)

## Equipment
* ID: Integer
* Name: String
* Description: String
* Comments: Array of Strings (Keeping a log of comments from members when they return the equipment)
* Image: Asset
* Availability: Array of Unavailable times (?)
* Category: String (Video, Audio, Lighting, Misc, etc.)
* Tags: Array of Strings

## Equipment Request
* ID: Integer
* User ID: Integer
* Type: String (Personal, TUTV Project)
* Content: Array of Equipment IDs
* Request Made: Date and Time
* Proposed Checkout: Date and Time
* Proposed Return: Date and Time
* Actual Checkout: Date and Time
* Actual Return: Date and Time
* Status: String (Pending (i.e. haven't been taken out yet), Open (i.e. taken out but not returned), Returned, Canceled)


I used Firestore for this assignment, my data model currently is a collection called 'scanHistory', and each record in scanHistory has:

**scanId:** Id entered by the user upon scanning, stored as number.

**Type:** Type of user scanning. Currently type of every scan will be 'student', but will be expanded upon in the future, stored as String

**isActive:** A boolean representing if the user's ID is active (True) or suspended (false)

**timestamp:** Stores the timestamp of when the user scanned their id. Stores as an epoch number, displayed as a readable timestamp on UI.

![image](https://github.com/user-attachments/assets/cba58ddf-7964-40b9-b3f3-c42755f12828)

## [LogIn](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Resources/FirstLogInViewController.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

    Password: ^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,50}$
    -Minimum 8 and maximum 50 characters
    -At least one uppercase letter
    -At least one lowercase letter
    -At least one number 

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/
    
    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,50}/

## [Create Profile](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/CreateProfileController.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}
    Password: ^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,50}$
    Name (firstname & lastname): ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß-\\s]{2,20}$

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/
  
    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,50}/

    Name (firstname & lastname): /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\s\-]{2,20}$/

## [Edit Profile](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/EditProfileViewController.swift)

Frontend (Swift):

    Password: ^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,50}$
    Name (firstname & lastname): ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß-\\s]{2,20}$

Backend (JavaScript):

    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,50}/

    Name (firstname & lastname): /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\s\-]{2,20}$/

## [Add Report](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/AddReportViewController.swift)

Frontend (Swift):

    Message: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,60}$

Backend (JavaScript):

    Message: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,60}$/

## [Add Friend](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Friend.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Get Friendlist](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Friend.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Delete Friend](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Friend.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Create Group](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Frontend (Swift):

    Name: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,40}$
    Datum: ^\d+$
    Start Location: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,50}$
    Destination: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,50}$
    Description: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,300}$
    Owner: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

Backend (JavaScript):

    Name: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,40}$/
    Datum: /^\d+$/
    Start Location: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,50}$/
    Destination: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,50}$/
    Description: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,300}$/
    Private Group: /^[01]$/
    Owner: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Update Group](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Frontend (Swift):

    Group ID: ^\d+$
    Name: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,40}$
    Datum: ^\d+$
    Start Location: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,50}$
    Destination: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,50}$
    Description: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()\\s]{5,300}$

Backend (JavaScript):

    Group ID: /^\d+$/
    Name: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,40}$/
    Datum: /^\d+$/
    Start Location: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,50}$/
    Destination: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,50}$/
    Description: /^(?=.*[a-z])[A-Za-zäÄüÜöÖß\d\s,.:\-_;!?=()]{5,300}$/
    Private Group: /^[01]$/

## [Get Groups](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Add Friends To Group](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Backend (JavaScript):

    Group ID: /^\d+$/
    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Delete Group Member](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Backend (JavaScript):

    Group ID: /^\d+$/
    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,5}))$/

## [Delete Group](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Group.swift)

Backend (JavaScript):

    Group ID: /^\d+$/
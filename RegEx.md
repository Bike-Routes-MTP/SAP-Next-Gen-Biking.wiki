### Tasks: 
1. Define/Rework reasonable regular expressions for the inputs.
2. The syntax for regular expressions in Swift and JavaScript are different! At the end, both should do the same.
3. Think about upcoming inputs and define regex for them.

Help links:
* https://stackoverflow.com/questions/39284607/swift-regex-for-password-validation <- Example
* https://regex101.com/ <- Best Editor for build and test regex in javascript! Maybe you need to find a Swift one or try and error.

## [LogIn](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Resources/FirstLogInViewController.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,5}

    Password: ^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,25}$
    -Minimum 8 and maximum 25 characters
    -At least one uppercase letter
    -At least one lowercase letter
    -At least one number 

Backend (JavaScript):

    EMail: /^(([^<>()\[\]\\.,;:\s@"]+(\.[^<>()\[\]\\.,;:\s@"]+)*)|(".+"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$/
    
    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,50}/

## [Create Profile](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/CreateProfileController.swift)

Frontend (Swift):

    EMail: ^(?=.*[A-Z])(?=.*[$@$!%*?&])(?=.*[0-9])(?=.*[a-z]).{10,15}$
    Password: ^(?=.*[A-Z])(?=.*[a-z])(?=.*[0-9]).{8,25}$
    Name (firstname & lastname): ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß\\s]{2,20}$

Backend (JavaScript):

    EMail: /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/
  
    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[$@$!%*?&])[A-Za-z\d$@$!%*?&]{10,15}/
    -Minimum 10 and maximum 15 characters
    -At least one uppercase letter
    -At least one lowercase letter
    -At least one number 
    -At least one special character

    Name (firstname & lastname): /^([a-zA-ZäÄüÜöÖß ]){2,20}$/

## [Edit Profile](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/EditProfileViewController.swift)

Similar to **Create Profile** but without email check.

## [Add Report](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/AddReportViewController.swift)

Frontend (Swift):

    Message: ^(?=.*[a-z])[a-zA-ZäÄüÜöÖß0-9,.:;!-?=()@\\s]{5,60}$

Backend (JavaScript):

    Message: ToDo
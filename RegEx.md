## [LogIn](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/Resources/FirstLogInViewController.swift)

Frontend (Swift):

    EMail: [A-Z0-9a-z.-_]+@[A-Z0-9a-z.-_]+\\.[A-Za-z]{2,3}
    Password: ^(?=.*[A-Z])(?=.*[$@$!%*?&])(?=.*[0-9])(?=.*[a-z]).{10,15}$

Backend (JavaScript):

    EMail: /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/
    
    Password: /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[$@$!%*?&])[A-Za-z\d$@$!%*?&]{10,15}/
    -Minimum 10 and maximum 15 characters
    -At least one uppercase letter
    -At least one lowercase letter
    -At least one number 
    -At least one special character

## [Create Profile](https://github.com/Bike-Routes-MTP/SAP-Next-Gen-Biking/blob/Development/src/xcode/MRNBike/CreateProfileController.swift)

Frontend (Swift):

    EMail: "^(?=.*[A-Z])(?=.*[$@$!%*?&])(?=.*[0-9])(?=.*[a-z]).{10,15}$"
    Password: "^(?=.*[A-Z])(?=.*[$@$!%*?&])(?=.*[0-9])(?=.*[a-z]).{10,15}$"
    Name (firstname & lastname): "^(?=.*[a-z])[a-zA-ZäÄüÜöÖß\\s]{2,20}$"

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
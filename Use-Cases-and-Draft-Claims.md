USE CASES FOR THE PROTOTYPE JAM APRIL 24th AND 25th

The two use cases below are meant to illustrate OIDC architecture when the IdP is a private entity and the City is the Client and also if the City is a IdP providing authorization for a more traditional web Client, say a start-up company participating in the Cisco KCMO living labs initiative.

Login Flow Use Case for Municipal Digital Service to End-User Use Case:

Roles
End-User
City Resident seeking to sing into a “Municipal Digital Service.”
Municipal Digital Service (“MDS”)
Universal, Persistent Login that Incorporates all City Services.
Identity Provider (“IdP”)
In this use case it would be Google, Facebook, Bing, Twitter, etc.
Houses both the Authorization Server and the Resource Server
Authorization Server provides the authenticating power
Resource Server houses the data the End-User has “stored”
Action
User wants to login into the City Digital Service without using a password and have persistent information retained over the course of time, different transactions and departments.
City wants to alleviate the burden of housing secured data, ie passwords etc. Also the city wants all MDS to work with more interoperability.
Data
End-User/Resident
Standard Claims for basic log-in to City
Subject ID
Name
Locale
Phone Number
Physical Address
Email Address
Gender
Client/MDS
Flow for Login
MDS Prepares an Authorization Request Containing the following request parameters.
Standard Claims for basic log-in to City
Subject
Name
Nickname
Preferred User Name
Locale
Phone Number
Physical Address
Email Address
Gender
Birthdate
MDS sends request to Authorization Server
Authorization Server Authenticates the End-User
Sub ID
Data: Sub
Type: String
Description: Subject-Identifier for the End-User at the Issuer
Name - William Evan Absher, Esq.
Data: Name
Type: String
Description: End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences.
Nickname - Evan
Data: Nickname
Type: String
Description: Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael.
Preferred User Name - @lawgod
Data: Prefered User name
Type: String
Description: Shorthand name by which the End-User wishes to be referred to at the RP, such as janedoe or j.doe. This value MAY be any valid JSON string including special characters such as @, /, or whitespace. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
Locale - West Bottoms, Kansas City, Mo U.S.
Data: Relative Geographic Location
Type: String
Description: End-User's locale, represented as a BCP47 [RFC5646] language tag. This is typically an ISO 639-1 Alpha-2 [ISO639‑1] language code in lowercase and an ISO 3166-1 Alpha-2 [ISO3166‑1] country code in uppercase, separated by a dash. For example, en-US or fr-CA. As a compatibility note, some implementations have used an underscore as the separator rather than a dash, for example, en_US; Relying Parties MAY choose to accept this locale syntax as well. Also since the municipality is the client it could be possible to implement ‘neighborhood’ type localities. Possibly even council districts.
Phone number - 816-789-9090
Data: Phone Number
Type: String
Description: End-User's preferred telephone number. E.164 [E.164] is RECOMMENDED as the format of this Claim, for example, +1 (425) 555-1212 or +56 (2) 687 2400. If the phone number contains an extension, it is RECOMMENDED that the extension be represented using the RFC 3966 [RFC3966] extension syntax, for example, +1 (604) 555-1234;ext=5678.
Data: Phone Number Verification
Type: Boolean
Description: True if the End-User's phone number has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this phone number was controlled by the End-User at the time the verification was performed. The means by which a phone number is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating. When true, the phone_number Claim MUST be in E.164 format and any extensions MUST be represented in RFC 3966 format.
Physical Address - 1308 w 11th St, Kansas City, Mo 64101
Data: Physical Address
Type: JSON Object
Description: End-User's preferred postal address. The value of the address member is a JSON [RFC4627] structure containing some or all of the members defined in Section 5.1.1.
Email - awesomerichlawyer@lawgod.com
Data: email address
Type: String
Description: End-User's preferred e-mail address. Its value MUST conform to the RFC 5322 [RFC5322] addr-spec syntax. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
Data: Email Verified
Type: Boolean
Description: True if the End-User's email address has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this e-mail address was controlled by the End-User at the time the verification was performed. The means by which an e-mail address is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
Gender - male
Data: Gender
Type: String
Description: End-User's gender. Values defined by this specification are female and male. Other values MAY be used when neither of the defined values are applicable.
Birthdate - 12/25/1983
Data: Birthdate
Type: String
Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Authorization server obtains End-User Consent/Authorization
Authorization server sends the end-user back to the MDS with Authorization Code
MDSt requests a response using the Authorization Code at the Token Endpoint.
MDS receives a response that contains an ID Token and Access Token in the response body.
MDS validates the ID token and retrieves the End-User's Subject Identifier.
Login Flow Use Case for Municipal IdP for Third-Party Relying Parties to End-User Use Case:

Roles
End-User
City Resident seeking to sing into a “Municipal Digital Service.”
Client, ala Google or Smart Cities Company
Desires access to End-User account, but might be an untrusted party.
This could still be an MDS, these two use cases are not mutually exclusive in this regard. The City could both be the IdP
Municipal IdP
Universal, Persistent Login that Incorporates all City Services.
Houses both the Authorization Server and the Resource Server
Authorization Server provides the authenticating power
Resource Server houses the data the End-User has “stored”
PRovides this service either directly through a City department or enterprise, ala Water Department, or
as a pseudo-utility through a regulated private company.
Action
User wants to login into the City Digital Service without using a password and have persistent information retained over the course of time, different transactions and departments.
City wants to alleviate the burden of housing secured data, ie passwords etc. Also the city wants all MDS to work with more interoperability.
Data
End-User/Resident
Standard Claims for basic log-in to City
Subject ID
Name
Locale
Phone Number
Physical Address
Email Address
Gender
Client/MDS
Flow for Login

Client Prepares an Authorization Request Containing the following request parameters.
Standard Claims for basic log-in to City
Subject
Name
Nickname
Preferred User Name
Locale
Phone Number
Physical Address
Email Address
Gender
Birthdate
Client sends request to Authorization Server
Authorization Server Authenticates the End-User
Sub ID
Data: Sub
Type: String
Description: Subject-Identifier for the End-User at the Issuer
Name - William Evan Absher, Esq.
Data: Name
Type: String
Description: End-User's full name in displayable form including all name parts, possibly including titles and suffixes, ordered according to the End-User's locale and preferences.
Nickname - Evan
Data: Nickname
Type: String
Description: Casual name of the End-User that may or may not be the same as the given_name. For instance, a nickname value of Mike might be returned alongside a given_name value of Michael.
Preferred User Name - @lawgod
Data: Prefered User name
Type: String
Description: Shorthand name by which the End-User wishes to be referred to at the RP, such as janedoe or j.doe. This value MAY be any valid JSON string including special characters such as @, /, or whitespace. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
Locale - West Bottoms, Kansas City, Mo U.S.
Data: Relative Geographic Location
Type: String
Description: End-User's locale, represented as a BCP47 [RFC5646] language tag. This is typically an ISO 639-1 Alpha-2 [ISO639‑1] language code in lowercase and an ISO 3166-1 Alpha-2 [ISO3166‑1] country code in uppercase, separated by a dash. For example, en-US or fr-CA. As a compatibility note, some implementations have used an underscore as the separator rather than a dash, for example, en_US; Relying Parties MAY choose to accept this locale syntax as well. Also since the municipality is the client it could be possible to implement ‘neighborhood’ type localities. Possibly even council districts.
Phone number - 816-789-9090
Data: Phone Number
Type: String
Description: End-User's preferred telephone number. E.164 [E.164] is RECOMMENDED as the format of this Claim, for example, +1 (425) 555-1212 or +56 (2) 687 2400. If the phone number contains an extension, it is RECOMMENDED that the extension be represented using the RFC 3966 [RFC3966] extension syntax, for example, +1 (604) 555-1234;ext=5678.
Data: Phone Number Verification
Type: Boolean
Description: True if the End-User's phone number has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this phone number was controlled by the End-User at the time the verification was performed. The means by which a phone number is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating. When true, the phone_number Claim MUST be in E.164 format and any extensions MUST be represented in RFC 3966 format.
Physical Address - 1308 w 11th St, Kansas City, Mo 64101
Data: Physical Address
Type: JSON Object
Description: End-User's preferred postal address. The value of the address member is a JSON [RFC4627] structure containing some or all of the members defined in Section 5.1.1.
Email - awesomerichlawyer@lawgod.com
Data: email address
Type: String
Description: End-User's preferred e-mail address. Its value MUST conform to the RFC 5322 [RFC5322] addr-spec syntax. The RP MUST NOT rely upon this value being unique, as discussed in Section 5.7.
Data: Email Verified
Type: Boolean
Description: True if the End-User's email address has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that this e-mail address was controlled by the End-User at the time the verification was performed. The means by which an e-mail address is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
Gender - male
Data: Gender
Type: String
Description: End-User's gender. Values defined by this specification are female and male. Other values MAY be used when neither of the defined values are applicable.
Birthdate - 12/25/1983
Data: Birthdate
Type: String
Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Authorization server obtains End-User Consent/Authorization
Authorization server sends the end-user back to the Client with Authorization Code
Clien requests a response using the Authorization Code at the Token Endpoint.
Client receives a response that contains an ID Token and Access Token in the response body.
Client validates the ID token and retrieves the End-User's Subject Identifier.
Liquor License Claims, Drawn from the Employee Liquor Permit Application

Roles
Applicant
Person
See attached OICD Standards
Resident of Kansas City
Locale, See attached OICD Standards
Physical Address
Birthdate
Data: Birthdate
Type: String
Description:End-User's birthday, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Employment Eligibility
Data: Employment Eligibility
Type: String
Description: Document and identifying numbers from the document proving eligibility to work in the US. Could be the following documents Social Security Card without employment restriction, U.S. Passport or Passport Card, Permanent Resident Card (i.e., Green Card), Foreign Passport with I-551 stamp MRIV, Employment Authorization Card, Form I-20 accompanied by Form I-94 or Form I-94A, Form DS-2019 accompanied by Form I-94 or Form I-94A, or Form I-94 or Form I-94A Arrival/Departure Record.
Data: Employment Eligibility Verification
Type: Boolean
Description: True if the End-User's employment eligibility has been verified; otherwise false. When this Claim Value is true, this means that the OP took affirmative steps to ensure that the End-User had documentation at the time the verification was performed. The means by which a employment eligibility is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
Claims Specifically for Liquor Permit
Aged 18- 20 years
Data: Birthdate Verification
Type: Boolean
Description: True if End-User has aged 18 years, but less than 20 years, otherwise false. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged between 18-20 years.
Aged 21 years
Data: Birthdate Verification
Type: Boolean
Description: True if the End-User has aged 21+ years, otherwise False. This means the OP has taken affirmative steps to verify against another URI that the End-User has aged 21 years.
Dangerous Offender (need more guidance from the City on what that means)
Should replicate Felony Claims below
Categorical Bar Felony (there are several felonies that trigger a categorical bar from ever receiving the permit, there would need to be a separate claim for each one: murder, voluntary manslaughter, forcible rape, forcible sodomy, kidnapping, false imprisonment, first degree child molestation, second degree child molestation, sexual abuse or an attempt to commit any of the preceding crimes)
Data: Felony
Type: Boolean
Description: False if End-User’s felon status has been verified as non-felon, True if there End-User’s felon status is verified as felon; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felon status and the OP took affirmative measures to confirm the data.
Conditional Bar for Crimes Against a Person Felony (This felony is bar only for a certain period of time and only for felonies that are classified as crimes against a person, which would need further clarification)
Data: Felony Crime Against a Person
Type: Boolean
Description: False if End-User’s felon status has been verified as a non felony crime against a person, True if there End-User’s felon status is verified as felony crime against a person; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm the data.
Data: Felony Crime Against a Person Conviction Date
Type: String
Description: End-User's conviction date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Data: Felony Crime Against a Person Conviction Date Verification
Type: Boolean
Description: False if End-User’s felony crime against a person conviction date has been verified as longer than 8 years, True if there End-User’s felony crime against a person conviction date is within 8 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm that the user was convicted of a felony crime against a person offense listed above, less than 8 years for the date of application.
Data: Felony Crime Against a Person Release Date
Type: String
Description: End-User's release date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Felony Crime Against a Person Release Date Verification
Type: Boolean
Description: False if End-User’s felony crime against a person release date has been verified as longer than 8 years ago, True if there End-User’s felony crime against a person release date is within 8 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish felony crime against a person status and the OP took affirmative measures to confirm that the user was released from prison for one of the above felony crime against a person conviction, less than 8 years ago from the date of application.
Conditional Bar for Drug Related Felonies (Here is the list provided in the application; involving the sale or possession of controlled substances or illegal drugs or narcotics, or intent to distribute controlled substances or illegal drugs or narcotics)
Data: Drug Related Felony
Type: Boolean
Description: False if End-User’s felon status has been verified as non drug related felony, True if the End-User’s drug related felony status is verified; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug-related felony status and the OP took affirmative measures to confirm the data.
Data: Drug Related Felony Conviction Date
Type: String
Description: End-User's conviction date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Data: Drug Related Felony Conviction Date Verification
Type: Boolean
Description: False if End-User’s Drug related drug related felony conviction date has been verified as longer than 4 years from the date of the application, True if there End-User’s drug related felony conviction date is within 4 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug related felony status and the OP took affirmative measures to confirm that the user was convicted of a felony offense listed above, less than 4 years from the date of the application.
Data: Felony Crime Against a Person Release Date
Type: String
Description: End-User's release date, represented as an ISO 8601:2004 [ISO8601‑2004] YYYY-MM-DD format. The year MAY be 0000, indicating that it is omitted. To represent only the year, YYYY format is allowed. Note that depending on the underlying platform's date related function, providing just year can result in varying month and day, so the implementers need to take this factor into account to correctly process the dates.
Felony Crime Against a Person Release Date Verification
Type: Boolean
Description: False if End-User’s drug related felony release date has been verified as longer than 4 years from the date of the application, True if there End-User’s drug related felony release date is within 4 years of the date of application; otherwise False. When this claim is True it means that the End-User provided necessary data to establish drug related felony status and the OP took affirmative measures to confirm that the user was released from prison for one of the above drug related felony convictions, less than 4 years from the date of the application.
Permit
Data: Permit Number
Type: String
Description: The associated number within regulated industries.
Data: Permit Status
Type: String
Description:
Data: Permit Status
Type: Boolean
Description: True if status of the permit is current, false if the status of the permit is revoked. The means by which a permit status is verified is context-specific, and dependent upon the trust framework or contractual agreements within which the parties are operating.
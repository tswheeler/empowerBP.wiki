# US#1: Download App from Apple App Store

# US#2: User Registration (Proiority #1)

* A user opens application, is presented with Log In or Sign Up, or Forgot Password. 
* A new user will continue to Sign Up page by pressing the corresponding button.
* The user will enter a Username, Password, and Email Address they would like to use to create an account.
  * If Username and Email Address provided are unique and not associated with another account, a new User account will be created with the corresponding Username, Password, and Email Address. User will be logged in and taken to Build Profile page.
  * If the Username or Email Address is already registered to an existing account, the user will be informed of this and asked to try again. 

# US#3: User Login (Proiority #1)
* A user opens application, is presented with Log In or Sign Up, or Forgot Password.
* An preexisting User will enter their Username and Password into the provided fields and press the "Log In" button.
  * If Username and Password correspond to an existing account, User is logged in and will be take to Home page.
  * If Username and Password do not match existing account, user will be informed of this and asked to try again.

# US#3.1: Forgot Password
* A user opens application, is presented with Log In or Sign Up, or Forgot Password.
* If existing user has forgotten login password, they press the corresponding button. 
* User is asked to provide email.
  * If Email Address corresponds to that of a user account, an email is sent to that address with instructions on how to reset User Password.
  * If Email Address does not correspond to existing account, user is informed of same and asked to try again.

# US#4: User Build Profile (static)

* After Signup, a new user is taken to a static screen explaining the steps to come in building a user profile. The user continues by pressing the appropriate button.
* The user is prompted to enter name, home province, weight (kg), height (cm), age (years) and sex. These are incorporated into user profile under **actorName** (string), **actorHomeProvince** (integer), **weight** (double), **height** (double), **age** (integer), and **sex** (boolean).
* The user is prompted to enter an estimated **physicalActivityLevel**. This is an integer and estimates moderate intensity, dynamic physical exercise in min/week.
* The user is prompted to visit https://www.projectbiglife.ca/sodium/ and calculate their daily sodium intake. They return to the app and enter an estimated **dailySodiumIntake**. This is an integer that estimate daily sodium in milligrams.  

_HomeProvince_:  
  
1=Alberta
  
2=British Columbia
  
3=Manitoba
  
4=New Brunswick
  
5=Newfoundland and Labrador
  
6=Nova Scotia
  
7=Ontario
  
8=Prince Edward Island
  
9=Quebec
  
10=Saskatchewan
  
11=Northwest Territories
  
12=Nunavut
  
13=Yukon

_Sex_:
  
0=female 
  
1=male

# US#4.1: User Chooses Goal
* The user's physicalActivityLevel and dailySodiumIntake are compared to the recommended amounts based on age and sex. 
  * If user's physicalActivityLevel is **less than** the recommended amount, provide "Exercise More" as option.
  * If user's dailySodiumIntake is **more than** the recommended amount, provided "Reduce Sodium Intake" as option.
  * Else, provide message that user currently meets recommended amount of exercise and sodium intake, but can choose a goal to continue to work on. Provide both options. 
* User chooses one InterventionGoal from available options.

_Recommended Daily Sodium based on age_: 
  

Adults 14-50 years – 1500 mg/day
  
Older adults 51-70 years – 1300 mg/day
  
Older adults over 70 years – 1200 mg/day

_Recommended Physical Activity Level_: 
  
For Adults 18+ – 150 minutes


# US#4.2: User Build Profile (recurring)

* User is now provided static set of AssessmentItems relating to InterventionGoal
* User rates each AssessmentItem on a scale of 1-5
* AssessmentItems are totalled based on COMB construct (three AssessmentItems per COMBConstruct); this score is an integer that is assigned to a user's profile
  * e.g. Sum of scores for three AssessmentItems for COMBConstruct AutomaticMotivation is assigned to AutomaticMotivationScore
* This is repeated for all six COMBConstructs
* User is congratulated for finishing the profile building and given instructions of how app will work (static)
* User is taken to Home page

# US#5.1: Determine User InterventionItems
* Initiated whenever a user completes the recurring profile (either new user or when user repeats profile in two weeks
* Find all interventions that **match** user hasInterventionGoal and are **within bounds** of maximumUserAge, minimumUserAge, appropriateForLocation, and appropriateFor(COMBConstruct)
  * All appropriate items get an _appropriatenessScore_ of 1
* All InterventionItems which have a **MostCommonBCT** associated with the User's **lowest** (COMBConstruct)Score get _appropriatenessScore_ +11(x+1)
  * **CommonBCT** associated with User's **lowest** Score get +10(x+1)
  * where x= -(COMBscore – next lowest COMB score) 

* All InterventionItems which have a **MostCommonBCT** associated with the User's **second lowest** (COMBConstruct)Score get _appropriatenessScore_ +10(x+1)
  * **CommonBCT** associated with User's **second lowest** Score get +10(x+1)
  * where x= -(COMBscore – next lowest COMB score)

* This continues until

* All InterventionItems which have a **MostCommonBCT** associated with the User's **highest** (COMBConstruct)Score get _appropriatenessScore_ +1
  * **CommonBCT** associated with User's **highest** Score get +0

* If tie: Automatic Motivation > Reflexive Motivation > Physical Opportunity > Social Opportunity > Psychological Capability > Physical Capability

* End result should be left with group of InterventionItems all ranked with score for appropriateness
 

* COMBConstructs are related to InterventionItems as such: 
  
![](http://imgur.com/iNUKJpL.png)
 
# US#5.2: Notify User of InterventionItem
* If it is a new day or if user has just completed recurring profile build 
* And if user has _less than or equal to five_ incomplete InterventionItems at present
* System will select InterventionItem with highest appropriatenessScore
  * If InterventionItem has been already provided to user within canRepeat time (in weeks), then system will select next Item
  * If InterventionItem has not already been provided, then it is sent to user. 


# US#6: Notify User of Resourse

# US#7: User Interacts With Task

# US#8: Rebuild Recurring Profile
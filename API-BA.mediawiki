= Authorization =
Authentication uses '''Basic Auth'''. Credentials (login/password) are provided by the administrators of the '''hrily''' platform.

= Usage =
Follows REST standards. Supported request types:
* '''GET''' – Retrieve dictionary data
* '''POST''' – Register a new client/family

== Request URL Structure ==
<pre>https://<account_name>.hrily.com/api/ba/<locale>/<module></pre>
Where:
* <code><account_name></code> – Your account name on '''hrily.com'''
* <code><locale></code> – Language (supported: <code>en</code>, <code>pl</code>, <code>de</code>)
* <code><module></code> – Resource name

= Endpoints =

== 1. Get Dictionary Data (Field Options) ==
=== Request ===
* '''Method''': <code>GET</code>
* '''URL''': <pre>https:<account_name>.hrily.com/api/ba/<locale>/customers/enums</pre>
* '''Example''': <code>https://headlogic.hrily.com/api/ba/en/customers/enums</code>

=== Response ===
<pre>
{
  "field_name": {
    "value": "display_name"
  }
}
</pre>

'''Example:'''
<pre>
{
  "status": {
    "227": "Active",
    "228": "Suspended",
    "296": "Tender",
    "297": "Pause"
  },
  "supplement": {
    "235": "Transport"
  },
   ...
}
</pre>

== 2. Register New Client ==
=== Request ===
* '''Method''': <code>POST</code>
* '''URL''': <pre>https:<account_name>.hrily.com/api/ba/<locale>/customers</pre>
* '''Example''': <code>https://headlogic.hrily.com/api/ba/en/customers</code>

=== Request Body Structure ===
<pre>
{
  "registration": {
    "customer": { ... },
    "addresses": [ { ... } ],
    "contacts": [ { ... } ],
    "care_recipients": [ { ... } ]
  }
}
</pre>


==== Customer Section ====
Contains all client data and requirements:

* '''status''' - Client status (single-select from <code>enums["status"]</code>)
* '''first_name''' - First name (text field)
* '''last_name''' - Last name (text field) 
* '''phone1''', '''phone2''' - Contact numbers (text fields)
* '''email''' - Email address (text field)
* '''customer_sex''' - Client's gender (single-select from <code>enums["customer_sex"]</code>)
* '''inquiry_number''' - Anonymized inquiry number (text field)
* '''sex''' - Required caregiver gender (multi-select array from <code>enums["sex"]</code>)
* '''caregiver_min_age''', '''caregiver_max_age''' - Age range for caregiver (text fields)
* '''tags''' - Client tags (multi-select array from <code>enums["tags"]</code>)
* '''caregiver_smoking''' - Smoking preference (multi-select array from <code>enums["smoking"]</code>)
* '''caregiver_drive_license''' - Driver's license requirement (multi-select array from <code>enums["drive_license"]</code>)
* '''clang_id''' - Required language (single-select from <code>enums["clang"]</code>)
* '''caregiver_level''' - Language proficiency level (single-select from <code>enums["level"]</code>)
* '''caregiver_covid_status''' - COVID status requirements (multi-select array from <code>enums["covid_status"]</code>)
* '''requirements_descr''' - Requirements description (text field)
* '''salary_expected''' - Expected salary (text field)
* '''supplement''' - Supplements (multi-select array from <code>enums["supplement"]</code>)
* '''supplement_price''' - Supplement value (text field)
* '''bill''' - Billing method (multi-select array from <code>enums["bill"]</code>)
* '''accommodation''' - Accommodation type (multi-select array from <code>enums["accommodation"]</code>)
* '''accommodation_desc''' - Accommodation description (text field)

==== Addresses Section ====
Array of address objects (multiple addresses allowed):

* '''address_type''' - Address type (multi-select array from <code>enums["address_type"]</code>)
* '''region''' - Country code (ISO Alpha-2)
* '''city''' - City name (text field)
* '''post_code''' - Postal code (text field)
* '''street''' - Street name (text field)
* '''number''' - Street number (text field)

==== Contacts Section ====
Array of contact persons (multiple contacts allowed):

* '''relationship''' - Relationship to client (single-select from <code>enums["relationship"]</code>)
* '''first_name''', '''last_name''' - Contact person's name (text fields)
* '''phone1''', '''phone2''' - Contact numbers (text fields)
* '''email''' - Email address (text field)
* '''region''', '''city''', '''post_code''', '''street''', '''number''' - Address details
* '''comments''' - Additional notes (text field)

==== Care Recipients Section ====
Array of care recipients (multiple recipients allowed):

* '''first_name''', '''last_name''' - Recipient's name (text fields)
* '''care_level''' - Care level (single-select from <code>enums["care_level"]</code>)
* '''requested_care_level''' - Requested care level (single-select from <code>enums["care_level"]</code>)
* '''care_from''' - Care start date (<code>YYYY-MM-DD</code>)
* '''care_from_asap''' - Start immediately (boolean: <code>0/1</code> or <code>true/false</code>)
* '''care_to''' - Care end date (<code>YYYY-MM-DD</code>)
* '''care_to_notlimit''' - Indefinite care (boolean)
* '''decision_id''' - Decision-making ability (single-select from <code>enums["decision_id"]</code>)
* '''relationship''' - Relationship to client (single-select from <code>enums["relationship"]</code>)
* '''sex''' - Recipient's gender (multi-select array from <code>enums["sex"]</code>)
* '''phone1''', '''phone2''', '''email''' - Contact details (text fields)
* '''birth_d''' - Birth date (<code>YYYY-MM-DD</code>)
* '''growth''' - Height in cm (text field)
* '''weight''' - Weight in kg (text field)
* '''smoking''' - Smoking status (single-select from <code>enums["smoking"]</code>)
* '''character''' - Personality traits (multi-select array from <code>enums["character"]</code>)
* '''hobby''' - Hobbies (multi-select array from <code>enums["hobby"]</code>)
* '''health_insurance''' - Health insurance status (boolean)
* '''care_insurance''' - Insurance number (text field)
* '''info''' - Additional notes (text field)
* '''comm_hearing''', '''comm_vision''', '''comm_speach''' - Communication abilities (ranking: <code>0-3</code>)
* '''orient_intime''', '''orient_inspace''', '''orient_people_rec''' - Orientation abilities (ranking: <code>0-3</code>)
* '''diseases''' - Illnesses (multi-select array from <code>enums["diseases"]</code>)
* '''courses''' - Required courses (multi-select array from <code>enums["courses"]</code>)
* '''exp_body''', '''exp_activities''', '''exp_moving''', etc. - Care experience requirements (multi-select arrays from respective enum keys)

'''Request Body Example:'''
<pre>
{
    "registration": {
        "customer": {
            "status": "227",
            "first_name": "Johann",
            "last_name": "Müller",
            "phone1": "100200300",
            "phone2": "200300400",
            "email": "test@hrily.com",
            "customer_sex": "m",
            "inquiry_number": "abc123",
            "sex": ["m", "f"],
            "caregiver_min_age": 40,
            "caregiver_max_age": 50,
            "tags": ["244","245"],
            "caregiver_smoking": ["20","21"],
            "caregiver_drive_license": ["24","25"],
            "clang_id": "2",
            "caregiver_level": "382",
            "caregiver_covid_status": ["67"],
            "requirements_descr": "info",
            "salary_expected": "info",
            "supplement": ["235"],
            "supplement_price": "100",
            "bill": ["236"],
            "partner_price": "200",
            "accommodation": ["179", "180"],
            "accommodation_desc": "info"
        },
        "addresses": [
            {
                "address_type": ["202"],
                "region": "DE",
                "city": "Berlin",
                "post_code": "10115",
                "street": "Kurfürstendamm",
                "number": "1"
            }
        ],
        "contacts": [
            {
                "relationship": "248",
                "first_name": "Ursula",
                "last_name": "Müller",
                "phone1": "101202303",
                "phone2": "",
                "email": "ursulamuller@hrily.com",
                "street": "Mickiewicza",
                "number": "12",
                "post_code": "30-001",
                "city": "Kraków",
                "region": "PL",
                "comments": "info"
            }
        ],
        "care_recipients": [
            {
                "first_name": "Elke",
                "last_name": "Müller",
                "care_level": "260",
                "requested_care_level": "260", 
                "care_from_asap": false,
                "care_from": "2025-04-01", 
                "care_to_notlimit": 0,
                "care_to": "2025-04-20",
                "decision_id": "2",
                "relationship": "248",
                "sex": "f",
                "phone1": "123456789",
                "phone2": "500600700",
                "email": "elkemuller@hrily.com",
                "birth_d": "1987-07-09",
                "growth": "176",
                "weight": "67",
                "smoking": "20",
                "character": ["42", "43"],
                "hobby": ["50"],
                "health_insurance": true,
                "care_insurance": "care_insurance",
                "info": "info",
                "comm_hearing": "0",
                "comm_hearing_descr": "info",
                "comm_vision": 1,
                "comm_vision_descr": "info",
                "comm_speach": "2",
                "comm_speach_descr": "info",
                "orient_intime": "3",
                "orient_intime_descr": "info",
                "orient_inspace": 0,
                "orient_inspace_descr": "info",
                "orient_people_rec": "1",
                "orient_people_rec_descr": "info",
                "diseases": ["85"],
                "other_disease_desc": "info",
                "courses": ["113", "115"],
                "courses_descr": "info",
                "exp_body": ["116"],
                "exp_body_descr": "info",
                "exp_activities": ["126"],
                "exp_activities_descr": "info",
                "exp_moving": ["128"],
                "exp_moving_descr": "info",
                "exp_nutrition": ["134"],
                "exp_nutrition_descr": "info",
                "exp_home": ["139"],
                "exp_home_descr": "info",
                "exp_freetime": ["147"],
                "exp_freetime_descr": "info",
                "exp_med": ["154"],
                "exp_med_descr": "info",
                "exp_sleep": ["167"],
                "exp_sleep_descr": "info",
                "transfer": ["170"],
                "transfer_descr": "info",
                "exp_other": ["175"],
                "exp_other_descr": "info",
                "help_resources": ["241"],
                "help_resources_descr": "info"
            }
        ]
    }
}
</pre>

=== Responses ===
* '''Success (200)''':
<pre>
{
  "registration_id": "123456"
}
</pre>

* '''Error (400)''':
<pre>
{
  "message": "Error description"
}
</pre>
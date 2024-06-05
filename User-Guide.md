## 1. Initial info

### 1.1. About Smabbler SaaS API

- Smabbler SaaS API is, like the name suggests, internet facing API and associated infrastructure that allows the usage of the Smabbler Algorithm capabilities with ease, in well known, REST API format.

### 1.2. API Structure

- 4 endpoints in two groups
  - `/analyze`
    - `/analyze/initialize`
    - `/analyze/status`
    - `/analyze/result`
  - `/algorithm`
    - `/algorithm/versions`

### 1.3. Statuses

There are 5 valid analysis statuses:

- `initialized` -> analysis was initialized
- `assigned`   -> analysis was assigned to processing node and waiting on being processed
- `processed`  -> analysis was processed and results waiting  
- `failed`     -> analysis failed due to reason mentioned in _message_ part of response
- `unknown`    -> status of analysis is unknown.

During normal operation, four (`initialized` | `assigned` | `processed` | `failed`) statuses are used to represent state of analysis.

The `unknown` status is given only in case of most critical issues and usually requires contacting support.

## 2. How To?

### 2.1. Assumptions

- That tool of choice used to send requests to API is already configured and in place.
- Whole use-case will be made using Postman, with Postman collection version of API definition.
- Important note: Starting from version 10.14, Postman has begun the process of discontinuing support for collections for Scratch Pad mode, that is, for not logged-in (offline) users.
For new installations, Scratch Pad will no longer be available, and for existing ones, it will be deprecated on August 16, 2023. To continue using collections, it will be necessary to use Postman in logged-in (online) mode.
If for any reason this is not an acceptable scenario for you, you may use another API client, such as Insomnia - all described steps will be analogous.

### 2.2. Initial steps

- API definition is usually distributed in [OpenAPI](https://www.openapis.org/) format or Postman collection with dedicated extensions.
- On non-production envs (which prod.api.smabbler.com is part of) new features and changes could be adopted quite dynamic
  - As such, please ensure that you have the latest version of API definition
- Ensure that you received:
  - `Username`
  - `Password`
  - `API Key`
  - `API definition`

### 2.3. API Key

- Each user should have its own, dedicated API Key, which will be used to enable usage of API, and enforce limits, according to given Usage Plan.
- At its form, API Key is a alphanumeric, user unique string.
- Each request should contain header `x-api-key` with given key.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/2d71e35e-7b7d-45c1-9787-0a65c9bf4077)

**Important note**: _For the purpose of this guide, the presented examples show where to input the required values directly, at the point of use.
However, in reality, for sensitive information, it is recommended to use the Variables mechanism and set the respective values as Secret, and then utilize these variables in the appropriate places.
Values such as the ApiKey, for instance, should be protected in this manner._

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/f3904d72-c99d-43ba-b3c4-2adf585115fb)
![image](https://github.com/Smabbler/PortalDocs/assets/171017870/91d6ea6f-5c4a-4427-bf7a-fc4d2cdfd419)

### 2.4. Reset password 

- Click on the "LOG IN" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/51f7a172-3cba-4419-84ca-bbd59f4001e9)
- Next, click on "Forgot your password?".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/e7eae940-6486-4b3b-ab89-f3ad569641b9)

- Then, press "Reset my password".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/5d90016a-e269-47f9-adb9-8c4e1065dce3)
- You should receive an email with a reset code in 5 minutes.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/63d5b5b0-218c-40fa-91fa-94aee9a386c7)

- Enter the code provided in the email into the "Code" field and then provide your new password. Click on "Change Password".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/c859999f-3d00-43b6-8dc5-9d4dad35792b)

- You can now log in with your new password by clicking "Sign in".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/84251867-6e38-4c84-addd-82dd1fc84bfa)

### 2.5. Steps (Postman)

#### 2.5.1. Ensure that collection is correctly imported, with given structure:

```
  - /analyze
    - /analyze/initialize (POST)
    - /analyze/status     (POST)
    - /analyze/result     (POST)
  - /algorithm
    - /algorithm/versions (GET)
```

#### 2.5.2. Initialize analysis by sending request to `/analyze/initialize` with:

- Valid `algorithmVersion` (which could be obtained from `/algorithm/versions` endpoint) 
- And `text` which is what you would like to analyze
- Example request body:
```
{
  "algorithmVersion": "devices",
  "text": "Dear [Name of Customer Support Representative], I am writing this email to express my disappointment and frustration with the AGD equipment that I recently purchased from your company."
}
```
- As a response, json with `operationId` will be given, in a form of:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890"
}
```
- Save it for future processing

#### 2.5.3. (Optional) Fetch status of analysis by sending `/analyze/initialize` result to `/analyze/status` endpoint

- Example request body:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890"
}
```

- Typical response looks like follows:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890",
    "status": "processed",
    "message": "Analyze was processed and results are waiting on fetch by limited period of time"
}
```

#### 2.5.4. Fetch result and associated status of analysis by sending `/analyze/initialize` result to `/analyze/result` endpoint
- Example request body:
```
{
    "operationId": "987654aa-123b-44dd-c567-1234567890",
    "status": "processed",
    "message": "Analyze result is ready and could be found under 'result'",
    "result": {
        "Id": "1688457241607",
        "Items": [
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@topic",
                "Category": "#replacement",
                "Result": "*invalid item replacement",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": "replacement",
                "CategoryMatchB": "-",
                "BaseMatchB": "replacement",
                "AttributeValueB": "-",
                "Cells": [...]
            },        
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@product issue",
                "Category": "#burst / burned out",
                "Result": "blown capacitor",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": ".blow",
                "CategoryMatchB": "-",
                "BaseMatchB": "blown",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@product issue",
                "Category": "#mechanical failure",
                "Result": ".deterioration",
                "Object": "pump bearing",
                "MatchA": "bearing",
                "CategoryMatchA": null,
                "BaseMatchA": "pump bearings",
                "AttributeValueA": null,
                "MatchB": ".deterioration",
                "CategoryMatchB": "-",
                "BaseMatchB": "worn",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@devices",
                "Category": "#pumps",
                "Result": "water pump",
                "Object": "water pump",
                "MatchA": "water pump",
                "CategoryMatchA": null,
                "BaseMatchA": "water pump",
                "AttributeValueA": null,
                "MatchB": "-",
                "CategoryMatchB": "-",
                "BaseMatchB": "-",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            {
                "IsEmpty": false,
                "Group": "cr",
                "Field": "cr",
                "OriginId": "S_0",
                "Text": "Water pump failed due to blown capacitor. Capacitor was replaced and unit restarted to then find pump bearings heavily worn.",
                "PartText": "-",
                "Model": "@devices",
                "Category": "#condenser",
                "Result": "capacitor",
                "Object": "capacitor",
                "MatchA": "capacitor",
                "CategoryMatchA": null,
                "BaseMatchA": "capacitor",
                "AttributeValueA": null,
                "MatchB": "-",
                "CategoryMatchB": "-",
                "BaseMatchB": "-",
                "AttributeValueB": "-",
                "Cells": [...]
            },
            ...
        ],
    ...
    }
}
```

### 2.6. Upgrade user subscription type from Whitelist to AWS Marketplace

#### 2.6.1. Scenario 1: User is not logged into their account with a Whitelist subscription
- Open your web browser and navigate to our product page on AWS Marketplace: https://aws.amazon.com/marketplace/pp/prodview-deowi4tmwux72

- On the product page "Auto-text-labeler | Beta", click "View purchase options" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/5b4d081e-eaba-4438-8771-264dbc48c60e)

- On the next page, press "Subscribe" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/1184ac41-70db-43d8-94b6-9ff17a85f158)

- Important: Upon subscribing, a section containing the "Set up your account" button will appear at the top of the page. Make sure to click on this button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/0f4aa373-2731-4361-b876-74c29325543f)

- If you prefer not to create a new account but want to upgrade your subscription, just provide us your already registered email with whitelist subscription type.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/4a15a4a5-4291-4ddd-bbd8-f05bb0708266)
- You will be asked if you want to upgrade account, press upgrade button to proceed. You will be asked to log in.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/40fd7bb8-816d-4953-85c6-0d64150f179e)

- After logging in, you will be redirected to a page with the "Upgrade" button. Click it. The Email field should display the email for which you are upgrading the subscription.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/766b0210-1ed9-4e87-8d37-17a7627dd97c)

- A window confirming the irreversible change of subscription will appear. Click "Yes".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/67c93a22-8d63-477a-8139-827c095de95c)

- An informational window confirming the successful subscription upgrade will be displayed.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/a0766cc6-49fa-409c-95dc-f598d04b5966)

- To confirm, go to the "Account" tab in the "Subscription" section. The current subscription information, i.e., "AWSMarketplace," should appear in the "Subscription type" field.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/150eea9a-b72c-48fd-8ec8-3ceb49760a69)

#### 2.6.2. Scenario 2: User is logged into their account with a Whitelist subscription

- Visit our product page on AWS Marketplace: https://aws.amazon.com/marketplace/pp/prodview-deowi4tmwux72

- On the product page "Auto-text-labeler | Beta", click "View purchase options" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/a8c8e926-744d-4edc-a61a-ec100abc60e9)

- On the next page, press "Subscribe" button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/84d73b09-9d87-44f5-97e0-af33ba62e636)

- Important: Upon subscribing, a section containing the "Set up your account" button will appear at the top of the page. Make sure to click on this button.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/c570ad04-82a4-49a4-befb-7c3d1da959ba)

- You will be redirected to a page with the "Upgrade" button. Click it. The Email field should display the email for which you are upgrading the subscription.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/b823e7c0-047d-40a4-a473-7943b21f4075)

- A window confirming the irreversible change of subscription will appear. Click "Yes".

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/b9c1b46e-83c5-44d4-beba-4bc31f68f187)

- An informational window confirming the successful subscription upgrade will be displayed.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/9d80f6c7-4fee-40a2-a567-ee344415dd3c)

- To confirm, go to the "Account" tab in the "Subscription" section. The current subscription information, i.e., "AWSMarketplace," should appear in the "Subscription type" field.

![image](https://github.com/Smabbler/PortalDocs/assets/171017870/150eea9a-b72c-48fd-8ec8-3ceb49760a69)

## 3. Contact

To contact us visit https://www.smabbler.com/#contact
Test Case ID: TC_LOGIN_01
Scenario: Login with valid credentials

Steps:
1. Open https://opensource-demo.orangehrmlive.com
2. Enter valid username
3. Enter valid password
4. Click Login

Expected Result:
User should be redirected to the dashboard


Test Case ID: TC_LOGIN_02
Scenario: Login with invalid password

Steps:
1. Open https://opensource-demo.orangehrmlive.com
2. Enter valid username
3. Enter invalid password
4. Click Login

Expected Result:
Error message should be displayed

Test Case ID: TC_LOGIN_03
Scenario: Login with empty fields

Steps:
1. Open https://opensource-demo.orangehrmlive.com
2. Leave username empty
3. Leave password empty
4. Click Login

Expected Result:
Validation message should appear

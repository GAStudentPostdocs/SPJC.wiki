Mostly the manager of this repository would not need to do anything and everything should work automatically. Sometimes, a little tweak might be required or if the manager needs to handover the task of managing, that might need to be performed. Here are some details on how to do this.

## Addition of new member

When a new person is added to the spreadsheet, ensure that order number has been incremented, the "Added on" date is correct and then play around and use trial-and-error on the "Phase offsets" cell for the new entry until the order on the `Schedule` sheet correctly starts from the next week onward i.e. no repetitions and no skips.

## Removal of a member

Sometimes people request to be removed from the list or they would be bumped if they do not pickup a paper on 2 of their turns. To remove someone, do the following:

1. Copy all rows in the `Schedule` sheet upto the present week (`⌃` + `C` or `⌘` + `C`) and paste them in-place as special case "Values only" (`⌃` + `⇧` + `V` or `⌘` + `⇧` + `V`). This should make these entries rigid removing the function inputs.
2. Now delete the row of the member to be removed in the `List` sheet.
3. Correct the order column to remove the skipped number.
4. Correct the "Phase Offset" in the last entry to bring back the order on the `Schedule` sheet to correctly start from the next week onward i.e. no repetitions and no skips.

## Re-enable "Send emails" workflow

Sometimes, after long inactivity in the repo, GitHub will automatically disable `cron` scheduled actions on public repositories such as the "Send emails" action we use here to send email every week. To fix this, simply go to [Actions and select "Send emails" workflow](https://github.com/GAStudentPostdocs/SPJC/actions/workflows/sendEmail.yml) and then you might see button called "Enable workflow" that you can click or click on the three dots on the top right and select "Enable workflow".

GitHub normally sends a notification to the owner of this repo whenever it disables workflows like this. So the owner of this repo should be on the lookout for such notifications that can come every few months.

## Manually running the "Send Emails" workflow or testing it

The manager can got to [Actions and select "Send emails" workflow](https://github.com/GAStudentPostdocs/SPJC/actions/workflows/sendEmail.yml) and click on "Run workflow" button. A checkbox will appear asking if you want this to be a test. Click on the check box if you are just testing and it would avoid sending emails to everyone on the list and will just send the email to itself.

## Required secrets to run "Send emails" workflow

"Send emails" workflow requires following [secrets](https://github.com/GAStudentPostdocs/SPJC/settings/secrets/actions) to work:

- `GSHEET_ID`: Spreadsheet ID of the SPJC roster. This is the string between `/d/` and `/edit?` in the url of the spreadsheet. This will not change unless you change the spreadsheet for some reason.
- `GSHEET_CLIENT_EMAIL`: The email of the service account that has permission to access the Google Spreadsheet. Again this will not change unless you change the spreadsheet itself. See below on how to setup.
- `GSHEET_PRIVATE_KEY`: The private key of the service account that has permission to access the Google Spreadsheet. Again this will not change unless you change the spreadsheet itself. See below on how to setup.
- `MAIL_USERNAME`: This is simply the SPJC mailer gmail address. This most probably would never change.
- `MAIL_PASSWORD`: If you create a new action or move the repository, this might need to be updated. In this case, follow instructions on [how to create app password here](https://support.google.com/accounts/answer/185833?sjid=8466789168369473379-NC&authuser=1).

### Setup of Credentials

#### Step 1: Setting Up Google Service Account

1. Login to [Google API Console](https://console.cloud.google.com/) using your SPJC Google account.
2. Navigate to the "Library" section and enable the Google Sheets API.
3. Go to the "Credentials" section, click on the "Create Credentials" drop-down button and select "Service Account".
4. Once the service account is created, a JSON file with the service account's credentials will be automatically generated. Download this file; you will need the `client_email` and `private_key`.
5. `client_email` actually reads like an email address, just very long and automatically generated.
6. `private_key` would look like an rsa key that starts with `-----BEGIN PRIVATE KEY-----\n` and ends in `\n-----END PRIVATE KEY-----\n`.

#### Step 2: Sharing the Spreadsheet

1. Open the Google Spreadsheet you want to use with this action and click on the "Share" button.
2. Add the `client_email` to the sharing settings with read permissions.

#### Step 3: Setting Up the GitHub Action

1. Navigate to the ["Secrets" section](https://github.com/GAStudentPostdocs/SPJC/settings/secrets/actions) in the repository settings and create new secrets for `GSHEET_CLIENT_EMAIL` storing `client_email` and `GSHEET_PRIVATE_KEY` storing `private_key`.

## Transferring management

### 1. SPJC Mailer access

Hand-off the login credentials of the google mail account. Never share these credentials publicly.

### 2. Give the new manager admin rights to this repo

1. Go to the repository [page>Settings>Collaborators and teams](https://github.com/GAStudentPostdocs/SPJC/settings/access).
2. Click “Add people”
Click the Add people button on the right side.
3. Enter the user’s GitHub username
Type the GitHub username of the person you want to invite.
4. Set their permission level
Choose Admin from the drop-down menu. This gives them full control over the repository.
5. Send the invitation
Click the Send invitation button.

### 3. Edit the wiki
Edit the [wiki home page here](https://github.com/GAStudentPostdocs/SPJC/wiki#to-get-added) to show the new manager's email address so that people can reach out to them to get added to the list.

### 4. Make them read this page
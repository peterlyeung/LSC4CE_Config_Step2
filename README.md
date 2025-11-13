# Life Science Cloud Configuration Records

This repository contains Life Science Cloud configuration records (LifeSciConfigCategory and LifeSciConfigRecord) for deployment to Salesforce orgs.

## Contents

This repository includes:
- **LifeSciConfigCategory** metadata files
- **LifeSciConfigRecord** metadata files with field values and assignments

The records deployed from this repository will have `isActive` and `isOrgLevel` set to `false` by default.

## GitHub Setup

To set up this repository on GitHub:

1. Initialize git (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Life Science Cloud configuration records"
   ```

2. Create a new repository on GitHub (do not initialize with README, .gitignore, or license)

3. Push to GitHub:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git branch -M main
   git push -u origin main
   ```

4. Update the deploy button URL in this README by replacing:
   - `YOUR_GITHUB_USERNAME` with your GitHub username
   - `YOUR_REPO_NAME` with your repository name

## Deploy to Salesforce

Click the button below to deploy this metadata to your Salesforce org using OAuth:

[![Deploy to Salesforce](https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png)](https://githubsfdeploy.herokuapp.com/?owner=YOUR_GITHUB_USERNAME&repo=YOUR_REPO_NAME&ref=main)

**Note:** Replace `YOUR_GITHUB_USERNAME` and `YOUR_REPO_NAME` in the URL above with your actual GitHub username and repository name after you push this code to GitHub.

### What happens when you click the button?

1. You'll be redirected to Salesforce to authenticate via OAuth
2. After authentication, the deployment will begin automatically
3. The metadata will be deployed to your authenticated org

## Manual Deployment

If you prefer to deploy manually:

1. Zip the following files and folders:
   - `package.xml`
   - `lifeSciConfigCategories/` folder
   - `lifeSciConfigRecords/` folder

2. Deploy using one of these methods:
   - **Workbench**: Go to Metadata/Deploy, choose the zip file, select "Single Package", "Auto Update Package", and "Rollback on Error"
   - **Salesforce CLI**: Use `sf project deploy start -d <path-to-zip>`
   - **VS Code**: Use the Salesforce Extension Pack

## Important Notes

- **Profile Requirement**: The assignments in LifeSciConfigRecord files use the "Medical Sales Representative" profile. Ensure this profile exists in your target org, or update the files to reference a different profile before deployment.
- **Entity Access**: Some records (like DbSchema records) reference specific entities. Ensure all referenced entities are accessible in your target org.
- **Activation**: After deploying from this repository, you may need to activate records by setting `isActive` and `isOrgLevel` to `true` where needed.

## Troubleshooting

### "No package.xml found"
Make sure `package.xml` is included in the zip file at the root level along with the metadata folders.

### "Enter an assignment level and an assignment ID"
This indicates the profile referenced in the assignments doesn't exist. Update the LifeSciConfigRecord files to reference an existing profile in your org.

### "Unable to find an enum or id that matches the value provided for: ObjectValue"
This means a referenced entity is not accessible in your org. Check the DbSchema record that failed and verify the entity exists and is accessible.

## Repository Structure

```
├── package.xml
├── lifeSciConfigCategories/
│   ├── AccountSearchSettings.lifeSciConfigCategory
│   ├── ApplicationSettings.lifeSciConfigCategory
│   └── ...
└── lifeSciConfigRecords/
    ├── ApplicationSettings_OrgLevel.lifeSciConfigRecord
    ├── DbSchema_Account.lifeSciConfigRecord
    └── ...
```


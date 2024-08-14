# Requirements
- `python3`
- Python dependencies - Can be installed using the included `requirements.txt` using the command `python3 -m pip install -r requirements.txt` or individually using the command `python3 -m pip install requests`.
- A [Kandji API Token](https://support.kandji.io/support/solutions/articles/72000560412-kandji-api) with the following permissions:
    - Custom Scripts
        - Create Custom Script
        - Update Custom Script
        - List Custom Scripts
        - Delete Custom Script (this is not needed if you won't be using the --delete argument)
    - Custom Profiles
        - Create Custom Profile
        - Update Custom Profile
        - List Custom Profile
        - Delete Custom Profile (this is not needed if you won't be using the --delete argument)
    <img alt="API Permissions" src="https://github.com/moojomoore/git2kandji/blob/main/images/kandji-api-requirements.png">
- Custom Scripts and/or Custom Profiles
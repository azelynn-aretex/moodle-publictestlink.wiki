# Quickstart
How to get the plugin working in no-time!

## Installation

### Through the Moodle Site
1. From the navbar, click on `Site Administration > Plugins` and inside the `Plugins` section, click on `Install plugins`.
2. Upload `publictestlink.zip`.
3. When prompted for a plugin type, select `Local plugin (local)`.
4. Click `Install plugin from the ZIP file`.

### Manual
1. Within your `moodle` folder, navigate to `/public/local` using your file explorer. Or, when using the terminal:
```bash
cd <MOODLE FOLDER>/public/local
```
If Moodle is installed in `/var/www/moodle`:
```bash
cd /var/www/moodle/public/local
```

2. Extract  `publictestlink.zip` in that folder. Your directory should now look like this:
```tree
<MOODLE FOLDER>/
└── public/
    └── local/
        └── publictestlink/
```
3. Go to your Moodle site and refresh. It should redirect you to an upgrade page. If it hasn't, click on `Site administration` on the navbar.
5. Complete the upgrade.

## Creating a Public Quiz
1. Create a quiz as usual
2. Open the quiz, and under `Settings`, click on the `Public Access Settings` dropdown.
<img width="467" height="580" alt="image" src="https://github.com/user-attachments/assets/168f7446-5466-4d39-aea1-87c4b5fe417a" />

3. Click on the `Make quiz public` checkbox and then click on `Save and display`
<img width="727" height="885" alt="image" src="https://github.com/user-attachments/assets/44003136-a42e-4e12-809e-2295c0993226" />

4. You can now copy the link under the `Quiz` tab (or from the `Settings` tab, under `Public Access Settings`).
<img width="855" height="391" alt="image" src="https://github.com/user-attachments/assets/53053adc-3a7d-4b2c-a8ff-9ebdbb92be3b" />
<img width="776" height="154" alt="image" src="https://github.com/user-attachments/assets/4fdc6178-12f1-48b9-bfa0-cf83584b31f4" />

## Accessing the Public Quiz
1. Open the copied link shared to you by the course teacher.
2. Sign up as a non-user. Simply enter your email address, first name, and last name.
<img width="807" height="279" alt="image" src="https://github.com/user-attachments/assets/8da786c3-a9b1-4b2b-beea-ed2fbd55c0bf" />

3. You may now take the quiz as usual.


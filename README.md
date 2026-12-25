# Greed Ear Test

A 15-minute listening test for a game in development. Thank you for trying it!

## Download

**[Download GreedEarTest.zip](https://github.com/themightykhoner/GreedEarTest/releases/latest/download/GreedEarTest.zip)** (about 225 MB, Windows only)

SHA-256: `f016d0267162e93b1a373f495cb0a2375ebce0c171025290941df0a38594bbc7`

## What you need

- A Windows 10 or 11 PC (64-bit)
- Headphones of any kind, with both sides working. Speakers won't work.
- A mouse

## How to run it

1. Unzip the whole folder somewhere, for example your Desktop. Don't run it from inside the zip.
2. Double-click `GreedEarTest.exe`.
3. If Windows SmartScreen warns about an unknown app, choose **More info**, then **Run anyway**. The program isn't signed.
4. Follow the screens: a short welcome, a left/right headphone check with volume and mouse speed, two practice clicks, then 16 rounds.

In each round the screen stays dark and someone walks around you. Turn with the mouse, aim where you hear their footsteps and click. Then press 1, 2 or 3 for what they wore (cloth, leather, plate) and how they moved (creeping, walking, sprinting).

Clicking outside the window pauses the test until you press Space. Backspace finishes early, and your answers so far are kept.

## Sending your results

At the end the test shows your scores and saves one file, `Results\EarTest_results_<date>.txt`, in the test's folder. If that folder can't be written to, the file goes in `Documents\Greed Ear Test` instead.

Please send that file to whoever gave you the test, or press **Copy results** and paste the text into a message.

## What the program collects

- **Nothing is sent anywhere.** The test doesn't use the internet or your network at all.
- **The results file** holds only your answers and scores, a few optional answers you typed, the test's version, and basic sound settings (sample rate, speaker setup, volume, mouse speed).
- **No personal details:** there's no computer name, user name or location in it, and no name at all unless you type one.
- **What it leaves on your PC:** settings in `%USERPROFILE%\AppData\LocalLow\Greed Ear Test`, and the window size under the registry key `HKEY_CURRENT_USER\Software\Greed Ear Test`. To remove everything, delete the test's folder, that folder and that key.

Third-party software and sounds are listed in the `LICENSES` folder inside the zip.

# Greed Ear Test

A listening test for a game in development. It takes about 20 to 25 minutes. Thank you for trying it!

## Download

**[Download GreedEarTest.zip](https://github.com/themightykhoner/GreedEarTest/releases/latest/download/GreedEarTest.zip)** (about 236 MB, Windows only)

SHA-256: `b941d8000e9c7948ccd623c6010a5d67e87bd68f3942ee52b87b8ebeec524de4`

## What you need

- A Windows 10 or 11 PC (64-bit)
- Headphones of any kind, with both sides working. Speakers won't work.
- A mouse

## How to run it

1. Unzip the whole folder somewhere, for example your Desktop. Don't run it from inside the zip.
2. Double-click `GreedEarTest.exe`.
3. If Windows SmartScreen warns about an unknown app, choose **More info**, then **Run anyway**. The program isn't signed.
4. Follow the screens:
   - a short welcome
   - a left/right headphone check with volume and mouse speed
   - **learn the sounds**: play plate, cloth and leather at each pace (creeping, walking, sprinting) as often as you like, then 3 quick checks that aren't scored
   - two practice clicks
   - 18 rounds of about half a minute each
   - a few optional questions

In each round the screen stays dark and someone moves around you. Turn with the mouse to face the direction their footsteps come from and click. Only left and right count, not height. Then answer two questions with the number keys:

- **Were they wearing plate?** 1 plate, 2 not plate (cloth or leather). You don't need to tell cloth from leather.
- **How were they moving?** 1 creeping, 2 walking, 3 sprinting.

Clicking outside the window pauses the test until you press Space. Backspace finishes early, and your answers so far are kept.

## Sending your results

At the end the test shows your scores and saves one file, `Results\EarTest_results_<date>.txt`, in the test's folder. If that folder can't be written to, the file goes in `Documents\Greed Ear Test` instead.

Please send that file to whoever gave you the test, or press **Copy results** and paste the text into a message.

## What the program collects

- **Nothing is sent anywhere.** The test doesn't use the internet or your network at all.
- **The results file** holds only your answers and scores, how often you played each example sound, a few optional answers you typed, the test's version, and basic sound settings (sample rate, speaker setup, volume, mouse speed).
- **No personal details:** there's no computer name, user name or location in it, and no name at all unless you type one.
- **What it leaves on your PC:** settings in `%USERPROFILE%\AppData\LocalLow\Greed Ear Test`, and the window size under the registry key `HKEY_CURRENT_USER\Software\Greed Ear Test`. To remove everything, delete the test's folder, that folder and that key.

## Versions

- **v3 (0.3.0):** one armour question, plate or not. Plate is heard half again as far, as in the game. The walker now always starts where you can hear them.
- **v2 (0.2.0):** learn the sounds first, 18 evenly mixed rounds, direction scored left and right only, longer comments.
- **v1 (0.1.0):** the first version, 16 rounds.

Third-party software and sounds are listed in the `LICENSES` folder inside the zip.

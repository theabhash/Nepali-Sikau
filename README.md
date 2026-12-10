# नेपाली सिकौं · Nepali Sikau

A small, child-friendly web app for learning Nepali step by step:

- स्वर (vowels) and व्यञ्जन (consonants): hear each letter, see its sound, and trace it with a finger
- रङ (colours), चाडपर्व (festivals) and खाना (foods), with picture games
- Stars, a progress bar for each topic, levels that unlock one by one, and a mixed practice test

It is a single `index.html` with no build step. Open it in a browser, or serve the folder with any static web server.

Privacy: no sign-in, no tracking. Progress is saved only in the browser's local storage on that device. The only outside request is for the Baloo 2 font from Google Fonts.

Sound uses the browser's speech synthesis: a Nepali voice if the device has one, otherwise Hindi, otherwise the romanised sound in English.

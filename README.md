# tian-policy

Privacy policies and terms of service for apps by Tian, published with GitHub Pages:
https://vanthien113.github.io/tian-policy/

- FuelLog privacy policy: https://vanthien113.github.io/tian-policy/fuellog-privacy-policy.html
- FuelLog terms of service: https://vanthien113.github.io/tian-policy/fuellog-terms.html

## Layout
Each app has its own folder (FuelLog: `car-fuel-log/`). Pages are built with Jekyll, and each policy file
starts with a `permalink` front matter that publishes it at the site root, so the public URLs don't
depend on the folder. Links inside the pages (`style.css`, `icons/...`) are relative to the site root.

## Adding an app
1. Make a folder for the app and copy `car-fuel-log/fuellog-privacy-policy.html` and
   `car-fuel-log/fuellog-terms.html` into it as `<app>-privacy-policy.html` and `<app>-terms.html`.
2. Change the `permalink` at the top of each file to `/<app>-privacy-policy.html` and `/<app>-terms.html`, then edit the text.
3. Put the app icon at `icons/<app>.png`.
4. Add a card for it in `index.html`.

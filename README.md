# Mon Compagnon

Demo website (in French) of a subscription service that secures the future of a dog when its owner can
no longer take care of it. Subscribers pay 6 € a month, 4 € of which go to a fund attached to their dog;
if needed, the dog is adopted by a member of the community and the fund is transferred to the new family.

## Features

- Sign-up / login (`signup.html`, `login.html`)
- Owner dashboard (`dashboard.html`): dog profile (breed, age, habits…), veterinary certificate,
  photo gallery with comments, current fund
- Dogs available for adoption (`dogs.html`) with a detail window, and an alert form for people looking
  for a dog (breed, maximum age)
- Home page with the latest dogs, a gallery of adopted dogs and rotating awareness messages

Everything runs in the browser: data is stored in `localStorage`, there is no back-end.

> **Demo only** – passwords are kept in clear text in the visitor's browser and photos are stored as
> base64 (the browser storage is limited to about 5 MB). A real service would need a server with
> hashed passwords and file storage.

## Run locally

```bash
npx serve .              # or: python3 -m http.server 8000
```

Then open the address shown in the terminal (e.g. http://localhost:3000).

## Structure

```
index.html · login.html · signup.html · dashboard.html · dogs.html
css/style.css    # styles
js/app.js        # all the logic (accounts, dog profiles, adoption list, slider…)
images/          # logo and photos
```

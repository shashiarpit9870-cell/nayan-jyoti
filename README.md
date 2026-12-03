# Nayan Jyoti Netra Parikshan Kendra: clinic app

A mobile-first web app for **Nayan Jyoti Netra Parikshan Kendra**, Kakor Tiraha, Auraiya, Uttar Pradesh 206244. Doctor: **Dr. Vivek Tiwari**.

It is one file (`index.html`) with no build step and no server. It works in English and Hindi, in light and dark mode, and on any phone browser.

## What customers can do

- **Home:** call either doctor number, open WhatsApp, book a visit, see the frame + lens price.
- **What is troubling you?** Tap a common problem (blurry distance, small print, screen headaches, red eyes, cloudy vision, child squinting, sunlight glare, broken glasses, eye injury). Each one explains the likely cause in simple words, what to do, and has buttons to book or see suggested glasses. The injury and sudden vision loss entry is marked urgent.
- **Eye care:** eye test, cataract consultation and surgery guidance, eye disease treatment, kids eye care, spectacles, repair.
- **Eyewear:** browse frames, then customize shape, frame type, material, colour, size, lens type (single vision, bifocal, progressive), thin lens and coatings (anti-glare, blue-cut, photochromic, UV). The price updates live.
- **Repair:** price list for nose pads, screws, hinges, bent frames, broken arms.
- **Book:** pick a service, date and time, then send a ready message on WhatsApp. Nothing is sent until the customer presses send in WhatsApp.
- **About:** doctor, address, timings, numbers, and a Directions button that opens Google Maps at 26.554143, 79.558408.

## Current prices (sample values, change to your real rates)

| Item | Price |
|---|---|
| Frame | ₹300 |
| Lens | ₹300 |
| Blue-cut coating (extra) | ₹300, so frame + lens + blue-cut = ₹900 |
| Anti-glare / Photochromic / UV (extra) | ₹200 / ₹400 / ₹100 |
| Thin lens / Bifocal / Progressive (extra) | ₹300 / ₹250 / ₹450 |
| Repairs | ₹20 to ₹100 (sample) |

## Put it online with GitHub Pages (free)

1. Sign in at github.com and create a new **public** repository, for example `nayan-jyoti`.
2. Choose **Add file, Upload files**. Upload `index.html` and `README.md`. Press **Commit changes**.
3. Open **Settings, Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, and press **Save**.
4. After a minute the app is live at `https://YOUR-USERNAME.github.io/nayan-jyoti/`. Anyone can open it in a browser, no account needed.
5. Make a QR code from that address and print it for the clinic counter.

## Change numbers, prices, frames and photos

Edits are done inside the app, then saved to GitHub.

1. Open the app, go to **About, Clinic login**, and enter the PIN (default **1234**).
2. Use the tabs **Contact**, **Prices**, **Frames**, **Services** to change anything. Frame photos can be added with the upload button on each frame.
3. Press **Download updated file**. This downloads a new `index.html` with your changes inside.
4. In your GitHub repository, choose **Add file, Upload files**, drop the new `index.html`, and commit. The app updates for everyone within a minute or two.

Until step 4 is done, changes show only on the phone where you made them.

You can also edit the settings by hand. Open `index.html` and find the block that starts with `<script type="application/json" id="cfg">`. It holds the clinic details, prices, frames and services as plain JSON. Increase the `rev` number by 1 whenever you edit it by hand, so phones that saved older changes switch to the new ones.

## Things to set before going public

- **PIN:** change it from `1234` (Admin, Contact, bottom of the page). The PIN only hides the admin screens. It is stored in the file, so it is not real security. Only people who can edit your GitHub repository can change what customers see.
- **WhatsApp number:** the field is empty, so WhatsApp uses the first doctor number (8077182828). If WhatsApp is on 8923908164, put that number in the WhatsApp field.
- **Timings:** currently "Mon–Sat, 10:00 AM – 7:00 PM" as a placeholder. Set the real timings.
- **Prices:** frame and lens are your figures. The extras and repair prices are samples.
- **Frame photos:** frames currently show drawings. Upload real photos in Admin, Frames.

## Contact details in the app

- Doctor phone 1: 8077182828
- Doctor phone 2: 8923908164
- Address: Kakor Tiraha, Auraiya, Uttar Pradesh 206244
- Map: coordinates 26.554143, 79.558408

## Notes

- Photos you upload in the admin screen are shrunk and stored inside `index.html` itself, so keep to a handful of photos to keep the file small. To use separate image files instead, put them in an `images/` folder in the repository and set `"img":"images/frame1.jpg"` for that frame in the cfg block.
- The app loads its fonts from Google Fonts. It still works without them, using the phone's default fonts.
- The symptom guide is general information, not a diagnosis. The app tells people to see Dr. Tiwari for an exam, and to seek urgent care for injury or sudden vision loss.

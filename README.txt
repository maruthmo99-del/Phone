Bosetech Phone Plug - Catalogue
================================
Website pages and catalogue are in index.html. Run the website from the project folder with "npm run dev" to serve product images correctly.

Where to edit:
- Devices, specs, payment figures and image paths: the "var D=[ ... ]" list inside the <script> near the bottom.
  Each row: [brand, model, RAM/storage, battery, display, deposit, daily payment, old price or null, image path]
  Full selling prices and instalment durations are not currently in the catalogue. Confirm them with the business before adding them.
- Referral code and order link: search for "REF011" and "eazy2get.com".
- Business name: search for "BOSETECH PHONE PLUG" and the <title> tag.
- Colours: the :root { --red, --or, ... } variables at the top of the <style> block.

Product images:
- Upload genuine, commercially authorized product photos to public/images/phones/.
- Use the exact filenames below; the catalogue maps each model/configuration to its local image path.
- Use a clean, high-resolution image that shows the correct phone. A single front-and-back composite is suitable.
- Images use object-fit: contain. If a file is absent or fails to load, the website displays a labelled placeholder.
- Only catalogue items with an image file in public/images/phones/ display a product photo; other items keep their labelled placeholders until photos are added.
- To add another catalogue item, add its product row to D with an image path such as "images/phones/brand-model-ram-storage.jpg", then upload that file at public/images/phones/brand-model-ram-storage.jpg.
- Do not add a product or brand category unless it is part of the actual catalogue and availability is confirmed.

Current catalogue image filenames (15 entries):
  safaricom-neon-ultra-2-4gb-64gb.png
  vivo-y05-4gb-64gb.jpg
  vivo-y11d-4gb-128gb.webp
  vivo-y21d-4gb-128gb.png
  oppo-a3x-4gb-64gb.jpg
  oppo-a3x-4gb-128gb.jpg
  oppo-a3-8gb-256gb.jpg
  oppo-a5-6gb-128gb.png
  oppo-reno-13f-4g-8gb-256gb.jpg
  zte-a36-2gb-64gb.jpg
  zte-a36-4gb-64gb.jpg
  zte-a56-4gb-128gb.webp
  zte-a76-4gb-128gb.png
  zte-a57-4gb-64gb.png
  realme-c100i-4gb-64gb.jpg

The current catalogue has Safaricom, Vivo, OPPO, ZTE and realme models. Samsung, Tecno, Infinix, iPhone and Redmi products are not currently listed, so their categories and product images are not shown.

To put it online with your own link: upload the folder to Netlify, Cloudflare Pages or GitHub Pages.

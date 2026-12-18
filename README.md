# Miami Dade Screen Printing

Live preview: **[screen-printing-quotes.vercel.app](https://screen-printing-quotes.vercel.app)**

**Stack:** React 19, TypeScript, Vite, React Router. Unit tests use Node's built-in test runner. Deployed on Vercel.

Client preview site built by [Ricardo Chong](https://github.com/Rickycastro1940). It is a standalone site based on the public pages at [miamidadescreenprinting.com](https://miamidadescreenprinting.com/). It is not a Floot project and it does not post into the shop's WordPress form.

Home, services, gallery, locations, and contact use the shop's published facts: phone, email, Miami address, daily hours, and the services it actually offers. The quote form uses the same required fields as the live contact form (name, phone, email, address, message). Submit checks those fields, then opens an email draft or copies the request. City pages and blog posts link to the live site instead of copying those articles.

## Run

```bash
npm install
npm test
npm run dev
```

Open `http://127.0.0.1:5173`.

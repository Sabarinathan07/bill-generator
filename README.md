# Bill Generator

A small web app that creates sample restaurant receipts as PDFs. Fill in the details, check the live preview and download.

**Live demo:** [bills.sabari.dev](https://bills.sabari.dev)

> The receipts contain made-up data, such as random times and table numbers. Use them for demos, design mock-ups and testing. They are not proof of a purchase, so don't use them for expense claims, tax or accounting.

## What it does

- **Restaurant details:** set the name, address and phone number.
- **Menu items:** add or remove items. Amounts and totals update as you type.
- **Batches:** choose a date range and the number of bills per day, and it creates one PDF for each bill.
- **Live preview:** see the receipt before you download it.
- **Private:** PDFs are made in your browser with jsPDF. There is no backend, account or database, and nothing you type is saved.

## Run it

You need Node.js 18.18 or later.

```bash
git clone https://github.com/Sabarinathan07/bill-generator.git
cd bill-generator
npm ci
npm run dev
```

Open <http://localhost:3000>.

For a production build, run `npm run build` and then `npm start`.

## How it is built

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 and jsPDF.

| File | What it does |
|---|---|
| `src/components/BillGenerator.tsx` | The form, preview and PDF drawing |
| `src/app/page.tsx` | The page around it |

jsPDF is loaded only when you click download, which keeps the first page load small.

## Limits

- A receipt fits up to seven items. More than that runs off the bottom of the PDF.
- There is no tax or discount line, so the gross amount always equals the subtotal.
- Each bill is a separate file. Your browser may ask for permission to download several at once.
- There are no automated tests yet.
